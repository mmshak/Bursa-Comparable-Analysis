#!/usr/bin/env python3
"""
Bursa Malaysia Comparable Analysis Digest
==========================================

Builds a weekly comps digest (Table 1: price multiples & dividend yield vs
sector median; Table 2: profitability & valuation quality for the largest
names per sector) for three Bursa Malaysia sectors, and emails it out.

Data source: KLSE Screener (klsescreener.com), which republishes Bursa
Malaysia's own official sector classification (e.g. Financial Services is
literally Bursa index 0010I) and links each figure back to the underlying
Bursa filing. No login is required for the pages this script uses.

WHAT THIS SCRIPT CANNOT DO THAT THE EMAILED VERSION CAN
---------------------------------------------------------
There is a second version of this digest that runs as a scheduled Claude
task: it does everything below, PLUS a live web-search research pass on every
flagged stock (why a "cheap" stock is cheap, and — selectively — why a
loss-making stock is loss-making, e.g. a one-off item, a PN17 distress
classification, an ownership change, or a turnaround signal), with findings
cited by source in a "Commentary" column. This plain Python script has no
language model or web-search capability, so it CANNOT reproduce that research
step — its "Commentary" column is statistical only ("this P/E is X% below
the sector median..."), and loss-making stocks are never highlighted here
regardless of whether something noteworthy is happening with them. If you
want that research layer in a self-hosted script, you'd need to add a call
to an LLM API with web search (e.g. the Anthropic API) per flagged stock,
which needs its own API key and has a per-run cost — not wired in here.

IMPORTANT — read before relying on this in production
-------------------------------------------------------
This script was written without the ability to test live HTTP requests
against klsescreener.com (the environment it was built in has no general
internet egress). The sector-table parsing uses pandas.read_html(), which
looks for the structure of an HTML <table> rather than a specific CSS class,
so it should be reasonably resilient to markup changes — but it has not
been run against the live site. The per-stock "Table 2" parsing is regex-based
against the page's visible text (looking for labels like "P/E", "P/B", "ROE",
etc.) which is more fragile. Run this once locally with `--dry-run` before
trusting it in a schedule, and expect to adjust COLUMN_MAP / the regex
patterns in `parse_stock_page()` if klsescreener's markup doesn't match.

Table 1 and Table 2 come from two different pages (a sector list vs. a
per-stock page), which may expose a stock's identifying code in different
formats (ticker vs. numeric Bursa code) — an earlier, interactively-built
version of this digest had a real bug where that mismatch silently broke
the Table-1/Table-2 cross-referencing. To sidestep that entirely, this script
cross-references the two tables by normalized company NAME (see
`normalize_name()`) rather than by code, since both pages will show a
recognizable name regardless of which code format they use. If Table 2's
"screens cheap + above-median ROE" highlight never fires even though it
logically should, check whether `normalize_name()` needs a smarter match
(e.g. Table 1 says "Duopharma Biotech Bhd" but Table 2 says "Duopharma
Biotech" — the current normalization strips common suffixes but may need
more added).

Usage
-----
    pip install -r requirements.txt
    python bursa_comps_digest.py --dry-run          # prints/saves HTML, no email
    python bursa_comps_digest.py                    # builds + sends email

Configuration is via environment variables (see README.md):
    GMAIL_ADDRESS       - the Gmail address to send FROM
    GMAIL_APP_PASSWORD  - a Gmail App Password (not your normal password)
    DIGEST_RECIPIENTS   - comma-separated list of recipient email addresses
"""

import os
import re
import sys
import argparse
import smtplib
import statistics as st
from datetime import date
from email.mime.multipart import MIMEMultipart
from email.mime.text import MIMEText

import requests

try:
    import pandas as pd
except ImportError:
    pd = None

USER_AGENT = ("Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 "
              "(KHTML, like Gecko) Chrome/120.0 Safari/537.36")

# ---------------------------------------------------------------------------
# Sector & stock configuration
# ---------------------------------------------------------------------------

# Bursa Malaysia's own sector index codes, as exposed by KLSE Screener at
# https://www.klsescreener.com/v2/markets/bursa/<INDEX_CODE>
SECTORS = {
    "AI / Technology": "0005I",       # Bursa "Technology" sector (0005I)
    "Financial Services": "0010I",    # Bursa "Financial Services" sector (0010I)
    "Healthcare": "0062I",            # Bursa "Health Care" sector (0062I)
}

# Table 2 (profitability/valuation quality) is deliberately restricted to
# the largest names per sector by market cap, since it needs a separate
# per-stock page fetch rather than one fetch per sector. Codes below were
# correct as of the date this script was written (Aug 2026) — re-derive
# them from the Table 1 output periodically, since index membership and
# market-cap rankings both drift over time.
TABLE2_STOCKS = {
    "AI / Technology": {
        "0097": "ViTrox Corp", "3867": "Malaysian Pacific Industries",
        "0128": "Frontken Corp", "0166": "Inari Amertron",
        "5005": "Unisem Malaysia", "5292": "UWC Bhd",
        "0208": "Greatech Technology", "5357": "SkyeChip Bhd",
    },
    "Financial Services": {
        "5819": "Hong Leong Bank", "1295": "Public Bank", "1155": "Malayan Banking",
        "5258": "BIMB Holdings", "1023": "CIMB Group", "5185": "Affin Bank",
        "1066": "RHB Bank", "1082": "Hong Leong Financial Grp",
        "1015": "AMMB Holdings", "2488": "Alliance Bank",
    },
    "Healthcare": {
        "5225": "IHH Healthcare", "5555": "Sunway Healthcare", "5878": "KPJ Healthcare",
        "7113": "Top Glove Corp", "5168": "Hartalega Holdings",
        "7153": "Kossan Rubber Industries", "7081": "Pharmaniaga", "7148": "Duopharma Biotech",
    },
}

SECTOR_ORDER = ["AI / Technology", "Financial Services", "Healthcare"]


# ---------------------------------------------------------------------------
# Fetching helpers
# ---------------------------------------------------------------------------

def fetch(url, timeout=20):
    resp = requests.get(url, headers={"User-Agent": USER_AGENT}, timeout=timeout)
    resp.raise_for_status()
    return resp.text


def fetch_sector_table(index_code):
    """
    Fetch a Bursa sector's constituent list from KLSE Screener and return a
    list of (code, name, price, pe, div_yield, market_cap) tuples.

    Uses pandas.read_html() to find the constituent table structurally
    rather than depending on a specific CSS class, which should survive
    minor markup changes better than a hand-written BeautifulSoup selector.
    You will likely need to adjust COLUMN_MAP below to match the actual
    column headers once you've run this against the live page once.
    """
    url = f"https://www.klsescreener.com/v2/markets/bursa/{index_code}"
    html = fetch(url)

    if pd is None:
        raise RuntimeError("pandas is required for sector table parsing — pip install pandas lxml")

    tables = pd.read_html(html)
    # Heuristic: the constituent table is the largest table with a
    # column that looks like it holds stock codes/names and a P/E-ish column.
    candidate = None
    for t in tables:
        cols = [str(c).strip().lower() for c in t.columns]
        if any("name" in c or "company" in c for c in cols) and len(t) > 3:
            candidate = t
            break
    if candidate is None and tables:
        candidate = max(tables, key=len)
    if candidate is None:
        raise RuntimeError(f"Could not find a constituent table on {url}")

    # Column name guesses — ADJUST THESE if your run shows different headers.
    # Print `candidate.columns` when running --dry-run --debug to check.
    col_map_guess = {
        "code": ["code", "stock code", "symbol"],
        "name": ["name", "company", "company name"],
        "price": ["price", "last price", "last"],
        "pe": ["p/e", "pe", "p/e ratio"],
        "dy": ["dividend yield", "div yield", "dy", "yield"],
        "cap": ["market cap", "mkt cap", "market capitalisation", "market capitalization"],
    }

    def find_col(colnames, options):
        lc = {str(c).strip().lower(): c for c in colnames}
        for opt in options:
            for lcname, orig in lc.items():
                if opt in lcname:
                    return orig
        return None

    resolved = {k: find_col(candidate.columns, v) for k, v in col_map_guess.items()}
    missing = [k for k, v in resolved.items() if v is None and k in ("name", "pe")]
    if missing:
        raise RuntimeError(
            f"Could not resolve columns {missing} on {url}. "
            f"Actual columns were: {list(candidate.columns)}. "
            f"Update col_map_guess in fetch_sector_table()."
        )

    def clean_num(v):
        if v is None:
            return None
        s = str(v).replace(",", "").replace("%", "").replace("RM", "").strip()
        s = re.sub(r"[^\d.\-]", "", s)
        if s in ("", "-", "."):
            return None
        try:
            return float(s)
        except ValueError:
            return None

    rows = []
    for _, r in candidate.iterrows():
        code = str(r[resolved["code"]]).strip() if resolved["code"] else ""
        name = str(r[resolved["name"]]).strip() if resolved["name"] else ""
        if not name or name.lower() == "nan":
            continue
        price = clean_num(r[resolved["price"]]) if resolved["price"] else None
        pe = clean_num(r[resolved["pe"]]) if resolved["pe"] else None
        dy = clean_num(r[resolved["dy"]]) if resolved["dy"] else None
        cap_raw = str(r[resolved["cap"]]) if resolved["cap"] else ""
        cap = parse_market_cap(cap_raw)
        rows.append((code, name, price, pe, dy, cap))
    return rows


def parse_market_cap(raw):
    """Parse strings like 'RM128.6B' / '567.2M' into a float (in RM)."""
    if not raw:
        return None
    s = raw.replace("RM", "").replace(",", "").strip()
    m = re.match(r"([\d.]+)\s*([BMK]?)", s, re.IGNORECASE)
    if not m:
        return None
    num = float(m.group(1))
    mult = {"B": 1e9, "M": 1e6, "K": 1e3, "": 1}[m.group(2).upper()]
    return num * mult


def parse_stock_page(code):
    """
    Fetch an individual stock's KLSE Screener page and regex out P/E, P/B,
    Price-to-Sales, ROE, EPS, DPS and dividend yield from the visible text.

    This is the more fragile half of the script (per-stock pages are less
    structured than the sector tables). If this comes back empty, open the
    page in a browser, view source, and adjust the patterns below.
    """
    from bs4 import BeautifulSoup

    url = f"https://www.klsescreener.com/v2/stocks/view/{code}"
    html = fetch(url)
    soup = BeautifulSoup(html, "html.parser")
    text = soup.get_text(separator=" ")
    text = re.sub(r"\s+", " ", text)

    def find_after(label_patterns):
        for pat in label_patterns:
            m = re.search(pat + r"[^\d\-]{0,10}(-?\d+\.?\d*)", text, re.IGNORECASE)
            if m:
                try:
                    return float(m.group(1))
                except ValueError:
                    continue
        return None

    pe = find_after([r"P/E\s*Ratio", r"\bP/E\b"])
    pb = find_after([r"P/B\s*Ratio", r"\bP/B\b"])
    psr = find_after([r"Price-to-Sales(?:\s*\(PSR\))?", r"\bPSR\b"])
    roe = find_after([r"\bROE\b"])
    eps = find_after([r"\bEPS\b"])
    dps = find_after([r"\bDPS\b"])
    dy = find_after([r"Dividend\s*Yield"])

    return {"code": code, "pe": pe, "pb": pb, "psr": psr, "roe": roe,
            "eps": eps, "dps": dps, "dy": dy}


# ---------------------------------------------------------------------------
# Table building (same logic as the prototype built interactively)
# ---------------------------------------------------------------------------

_NAME_SUFFIXES = re.compile(
    r"\b(berhad|bhd\.?|corp(?:oration)?|group|grp|holdings?|technology|technologies|"
    r"industries|malaysia|international|resources|solutions|services)\b",
    re.IGNORECASE,
)


def normalize_name(name):
    """
    Loosely normalize a company name for cross-referencing Table 1 and Table 2
    rows without relying on stock codes matching between the two source pages
    (see the module docstring for why). Lowercases, strips common corporate
    suffixes, and collapses whitespace/punctuation.
    """
    n = name or ""
    n = _NAME_SUFFIXES.sub(" ", n)
    n = re.sub(r"[^a-z0-9 ]", " ", n.lower())
    n = re.sub(r"\s+", " ", n).strip()
    return n


def build_table1(rows):
    pes = [r[3] for r in rows if r[3] and r[3] > 0]
    if not pes:
        return [], None
    med_pe = st.median(pes)
    out = []
    for code, name, price, pe, dy, cap in rows:
        if pe is None or pe <= 0:
            flag, reason, screen = "loss-making (n/m)", (
                "This company is loss-making on a trailing basis, so its price-to-earnings "
                "ratio is not meaningful and it has been excluded from the cheap/expensive comparison."
            ), False
        else:
            pct = (pe - med_pe) / med_pe * 100
            if pe < med_pe * 0.7:
                flag, screen = "well below median", True
                dy_txt = f", and pays a trailing dividend yield of {dy:.2f}%" if dy is not None else ", and has paid no dividend in the trailing twelve months"
                reason = (f"Its price-to-earnings ratio of {pe:.1f}x is {abs(pct):.0f}% below the sector median of "
                          f"{med_pe:.1f}x{dy_txt}. It screens as statistically cheap vs peers on this measure alone — "
                          f"not a recommendation, worth understanding why before treating it as a buy signal.")
            elif pe < med_pe:
                flag, screen = "below median", False
                reason = f"Its price-to-earnings ratio of {pe:.1f}x is {abs(pct):.0f}% below the sector median of {med_pe:.1f}x."
            elif pe > med_pe * 1.3:
                flag, screen = "well above median", False
                reason = f"Its price-to-earnings ratio of {pe:.1f}x is {pct:.0f}% above the sector median of {med_pe:.1f}x."
            else:
                flag, screen = "above median", False
                reason = f"Its price-to-earnings ratio of {pe:.1f}x is {pct:.0f}% above the sector median of {med_pe:.1f}x."
        out.append(dict(code=code, name=name, price=price, pe=pe, dy=dy, cap=cap,
                         flag=flag, reason=reason, screen=screen))
    return out, med_pe


def fmt_cap(c):
    if c is None:
        return "n/a"
    return f"RM{c/1e9:.1f}B" if c >= 1e9 else f"RM{c/1e6:.0f}M"


def render_table1_html(title, rows, med_pe, med_dy):
    rows_sorted = sorted(rows, key=lambda r: r["name"].lower())
    html = [f"<h3 style='margin-bottom:2px'>{title} &mdash; Table 1: Price multiples &amp; dividend yield</h3>"]
    html.append(f"<p style='margin:2px 0 10px 0;color:#555;font-size:13px;line-height:1.5'>"
                f"Sector median P/E: <b>{med_pe:.1f}x</b>. Median trailing dividend yield: "
                f"<b>{med_dy:.2f}%</b> (shown for reference only). {len(rows)} constituents, alphabetical. "
                f"Yellow rows screen as statistically cheap vs peers on P/E — see \"Commentary\". This column is "
                f"statistical only in this self-hosted script (no web-research pass is run here — see the module "
                f"docstring); loss-making rows are never highlighted in this version regardless of context. "
                f"Not investment advice.</p>")
    html.append("<table style='border-collapse:collapse;width:100%;font-size:13px'>")
    html.append("<tr style='background:#f2f2f2;text-align:left'>"
                 "<th style='padding:4px 8px;border:1px solid #ddd'>Code</th>"
                 "<th style='padding:4px 8px;border:1px solid #ddd'>Company</th>"
                 "<th style='padding:4px 8px;border:1px solid #ddd'>Price (RM)</th>"
                 "<th style='padding:4px 8px;border:1px solid #ddd'>P/E</th>"
                 "<th style='padding:4px 8px;border:1px solid #ddd'>Trailing Dividend Yield</th>"
                 "<th style='padding:4px 8px;border:1px solid #ddd'>Market Cap</th>"
                 "<th style='padding:4px 8px;border:1px solid #ddd'>P/E vs Sector Median P/E</th>"
                 "<th style='padding:4px 8px;border:1px solid #ddd'>Commentary</th></tr>")
    for r in rows_sorted:
        pe_s = f"{r['pe']:.1f}x" if r["pe"] and r["pe"] > 0 else "n/m"
        dy_s = f"{r['dy']:.2f}%" if r["dy"] is not None else "None paid (trailing 12 months)"
        price_s = f"{r['price']:.3f}" if r["price"] is not None else "n/a"
        bg = "background:#fff6b3;" if r["screen"] else ""
        html.append(f"<tr style='{bg}'>"
                     f"<td style='padding:4px 8px;border:1px solid #eee'>{r['code']}</td>"
                     f"<td style='padding:4px 8px;border:1px solid #eee'>{r['name']}</td>"
                     f"<td style='padding:4px 8px;border:1px solid #eee'>{price_s}</td>"
                     f"<td style='padding:4px 8px;border:1px solid #eee'>{pe_s}</td>"
                     f"<td style='padding:4px 8px;border:1px solid #eee'>{dy_s}</td>"
                     f"<td style='padding:4px 8px;border:1px solid #eee'>{fmt_cap(r['cap'])}</td>"
                     f"<td style='padding:4px 8px;border:1px solid #eee'>{r['flag']}</td>"
                     f"<td style='padding:4px 8px;border:1px solid #eee;font-size:12px;color:#444'>{r['reason']}</td></tr>")
    html.append("</table>")
    return "".join(html)


def render_table2_html(title, stocks, table1_screen_by_norm_name, caveat=""):
    valid = [s for s in stocks if s["pe"] and s["pb"] is not None and s["roe"] is not None]
    html = [f"<h3 style='margin-bottom:2px'>{title} &mdash; Table 2: Profitability &amp; valuation quality</h3>"]
    if not valid:
        html.append("<p style='color:#b3261e;font-size:13px'>No usable data parsed for this group — "
                     "check parse_stock_page() against the current page markup.</p>")
        return "".join(html)
    med_pb = st.median([s["pb"] for s in valid])
    med_roe = st.median([s["roe"] for s in valid])
    margins = [(s["psr"] / s["pe"] * 100) for s in valid if s["psr"] is not None and s["pe"]]
    med_margin = st.median(margins) if margins else None
    html.append(f"<p style='margin:2px 0 8px 0;color:#555;font-size:13px;line-height:1.5'>"
                f"Largest names in this sector by market cap. Median P/B: <b>{med_pb:.2f}x</b>, median ROE: "
                f"<b>{med_roe:.1f}%</b>" + (f", median estimated net margin: <b>{med_margin:.1f}%</b>" if med_margin else "") +
                f". Net margin is estimated as price-to-sales &divide; price-to-earnings — treat values above ~50% "
                f"with suspicion, especially for bank holding companies with large associate-income streams. "
                f"Rows shaded yellow screen as both statistically cheap (Table 1) and above-median ROE within this "
                f"group — a value-plus-quality data screen, not a recommendation; see \"Commentary\".</p>")
    if caveat:
        html.append(f"<p style='margin:0 0 8px 0;font-size:12px;color:#8a6d00;background:#fffbe6;"
                     f"border:1px solid #f0e2a3;padding:6px 8px'>{caveat}</p>")
    html.append("<table style='border-collapse:collapse;width:100%;font-size:13px'>")
    html.append("<tr style='background:#f2f2f2;text-align:left'>"
                 "<th style='padding:4px 8px;border:1px solid #ddd'>Code</th>"
                 "<th style='padding:4px 8px;border:1px solid #ddd'>Company</th>"
                 "<th style='padding:4px 8px;border:1px solid #ddd'>P/B</th>"
                 "<th style='padding:4px 8px;border:1px solid #ddd'>ROE</th>"
                 "<th style='padding:4px 8px;border:1px solid #ddd'>Est. Net Margin</th>"
                 "<th style='padding:4px 8px;border:1px solid #ddd'>EPS (sen)</th>"
                 "<th style='padding:4px 8px;border:1px solid #ddd'>DPS (sen)</th>"
                 "<th style='padding:4px 8px;border:1px solid #ddd'>Commentary</th></tr>")
    for s in sorted(valid, key=lambda s: s["name"].lower()):
        margin = (s["psr"] / s["pe"] * 100) if (s["psr"] is not None and s["pe"]) else None
        margin_s = f"{margin:.1f}%" if margin is not None else "n/m"
        margin_broken = margin is not None and margin > 50
        cheap_on_table1 = table1_screen_by_norm_name.get(normalize_name(s["name"]), False)
        quality_screen = (not margin_broken) and cheap_on_table1 and s["roe"] >= med_roe
        if margin_broken:
            bg = "background:#fff0f0;"
            reason = "Estimated net margin exceeds 50% — likely a distorted estimate (see note above), not a genuinely reliable figure."
        elif quality_screen:
            bg = "background:#fff6b3;"
            reason = (f"Screens statistically cheap vs peers on trailing P/E (Table 1) and has ROE of {s['roe']:.1f}%, "
                      f"at or above this group's median of {med_roe:.1f}% — cheap and reasonably profitable together, "
                      f"not just cheap. Still not a recommendation; worth checking why before acting.")
        else:
            bg = ""
            reason = ""
        html.append(f"<tr style='{bg}'>"
                     f"<td style='padding:4px 8px;border:1px solid #eee'>{s['code']}</td>"
                     f"<td style='padding:4px 8px;border:1px solid #eee'>{s['name']}</td>"
                     f"<td style='padding:4px 8px;border:1px solid #eee'>{s['pb']:.2f}x</td>"
                     f"<td style='padding:4px 8px;border:1px solid #eee'>{s['roe']:.1f}%</td>"
                     f"<td style='padding:4px 8px;border:1px solid #eee'>{margin_s}{' &#9888;' if margin_broken else ''}</td>"
                     f"<td style='padding:4px 8px;border:1px solid #eee'>{s['eps'] if s['eps'] is not None else 'n/a'}</td>"
                     f"<td style='padding:4px 8px;border:1px solid #eee'>{s['dps'] if s['dps'] is not None else 'n/a'}</td>"
                     f"<td style='padding:4px 8px;border:1px solid #eee;font-size:12px;color:#444'>{reason}</td></tr>")
    html.append("</table>")
    return "".join(html)


# ---------------------------------------------------------------------------
# Orchestration
# ---------------------------------------------------------------------------

FIN_SERVICES_CAVEAT = (
    "Rows marked &#9888; have an estimated net margin above 50%, which usually signals the "
    "price-to-sales and price-to-earnings figures aren't measuring the same thing cleanly rather "
    "than a genuinely unusual margin — most often seen in banking groups (like Hong Leong "
    "Financial Group and Hong Leong Bank) with large associate or joint-venture income (e.g. "
    "stakes in Bank of Chengdu and Bank of Sichuan Xinwang) that flows into profit but isn't "
    "counted as \"sales\". Treat those figures as unreliable rather than as evidence of an "
    "exceptionally profitable bank."
)


def build_digest(debug=False):
    today = date.today().strftime("%d %B %Y")
    sections = []
    for sector_name in SECTOR_ORDER:
        index_code = SECTORS[sector_name]
        rows = fetch_sector_table(index_code)
        if debug:
            print(f"[debug] {sector_name}: fetched {len(rows)} constituents from index {index_code}")
        table1_rows, med_pe = build_table1(rows)
        med_dy_vals = [r[4] for r in rows if r[4] is not None]
        med_dy = st.median(med_dy_vals) if med_dy_vals else 0.0
        if med_pe is None:
            sections.append(f"<h3>{sector_name}</h3><p>Could not build Table 1 — no valid P/E data parsed.</p>")
            continue
        section_html = render_table1_html(sector_name, table1_rows, med_pe, med_dy)

        # Cross-reference by normalized company name (see module docstring for why not by code).
        table1_screen_by_norm_name = {normalize_name(r["name"]): r["screen"] for r in table1_rows}

        stock_codes = TABLE2_STOCKS.get(sector_name, {})
        stocks = []
        for code, name in stock_codes.items():
            try:
                parsed = parse_stock_page(code)
                parsed["name"] = name
                stocks.append(parsed)
            except Exception as e:
                if debug:
                    print(f"[debug] failed to parse {code} ({name}): {e}")
        caveat = FIN_SERVICES_CAVEAT if sector_name == "Financial Services" else ""
        section_html += render_table2_html(sector_name, stocks, table1_screen_by_norm_name, caveat=caveat)
        sections.append(section_html)

    intro = (
        "<p style='line-height:1.5'>Table 1 covers price multiples and dividend yield vs each sector's median P/E, "
        "across every constituent of Bursa Malaysia's official sector classification. Table 2 covers profitability "
        "and valuation quality (P/B, ROE, estimated net margin) for the largest names per sector by market cap. "
        "True bank-specific ratios (net interest margin, cost-to-income/efficiency ratio, non-performing loan ratio) "
        "and a multi-year self-comparison view are not yet included. Dividend yield is trailing/current only.</p>"
        "<p style='font-size:12px;color:#888;background:#fafafa;border:1px solid #eee;padding:8px 10px;line-height:1.5'>"
        "Yellow highlighting in Table 1 flags stocks that screen as statistically cheap vs their own peer group on "
        "trailing P/E alone — a data screen, not a recommendation. It does not explain why a stock is cheap, and does "
        "not consider price trend or momentum. This digest is informational only and is not investment advice.</p>"
    )

    html = f"""
    <div style="font-family:Arial,Helvetica,sans-serif;max-width:1100px">
    <h2 style="margin-bottom:2px">Bursa Malaysia Weekly Comps Digest &mdash; AI/Technology, Financial Services, Healthcare</h2>
    <p style="color:#666;margin-top:0">{today}</p>
    {intro}
    {'<div style="height:22px"></div>'.join(sections)}
    </div>
    """
    return html


def send_email(html, subject=None):
    gmail_address = os.environ["GMAIL_ADDRESS"]
    gmail_app_password = os.environ["GMAIL_APP_PASSWORD"]
    recipients = [r.strip() for r in os.environ["DIGEST_RECIPIENTS"].split(",") if r.strip()]
    if not recipients:
        raise RuntimeError("DIGEST_RECIPIENTS is empty")

    subject = subject or f"Bursa Malaysia Comps Digest — {date.today().strftime('%d %b %Y')}"
    msg = MIMEMultipart("alternative")
    msg["Subject"] = subject
    msg["From"] = gmail_address
    msg["To"] = ", ".join(recipients)
    msg.attach(MIMEText(html, "html"))

    with smtplib.SMTP_SSL("smtp.gmail.com", 465) as server:
        server.login(gmail_address, gmail_app_password)
        server.sendmail(gmail_address, recipients, msg.as_string())


def main():
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("--dry-run", action="store_true", help="Build the digest and save to digest_output.html, but don't email it")
    parser.add_argument("--debug", action="store_true", help="Print extra diagnostic info while fetching/parsing")
    args = parser.parse_args()

    html = build_digest(debug=args.debug)

    if args.dry_run:
        with open("digest_output.html", "w") as f:
            f.write(f"<!DOCTYPE html><html><head><meta charset='utf-8'></head><body>{html}</body></html>")
        print("Dry run complete — wrote digest_output.html (no email sent).")
        return

    send_email(html)
    print("Digest emailed successfully.")


if __name__ == "__main__":
    sys.exit(main())
# Bursa-Comparable-Analysis
