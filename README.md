# OptimusAutomate_FileOrganizer
"""
============================================================
  OPTIMUS AUTOMATE — Virtual Internship Program
  Python Programming Internship
  Task 3: File Organizer Script

  Developer : Hira Sarwar
  Program   : Python Programming
============================================================

Organizes files in a directory by type, date, or name.
Supports custom rules, logs all actions, and offers
a dry-run mode to preview changes without touching files.

Usage examples
--------------
  python file_organizer.py /path/to/folder                 # organize by type (default)
  python file_organizer.py /path/to/folder --by date       # organize by creation date
  python file_organizer.py /path/to/folder --by name       # organize alphabetically
  python file_organizer.py /path/to/folder --dry-run       # preview only
  python file_organizer.py /path/to/folder --rules rules.json  # use custom rules
"""

import argparse
import json
import logging
import os
import shutil
import sys
from datetime import datetime
from pathlib import Path

# ─── Logging ──────────────────────────────────────────────

def setup_logging(log_file: str) -> logging.Logger:
    logger = logging.getLogger("file_organizer")
    logger.setLevel(logging.DEBUG)

    fmt = logging.Formatter("%(asctime)s  %(levelname)-8s  %(message)s",
                            datefmt="%Y-%m-%d %H:%M:%S")

    fh = logging.FileHandler(log_file, encoding="utf-8")
    fh.setFormatter(fmt)
    logger.addHandler(fh)

    ch = logging.StreamHandler()
    ch.setFormatter(fmt)
    logger.addHandler(ch)

    return logger


# ─── Default Rules ────────────────────────────────────────

DEFAULT_RULES: dict[str, list[str]] = {
    "Documents":   [".pdf", ".doc", ".docx", ".txt", ".odt", ".rtf", ".md"],
    "Spreadsheets":[".xls", ".xlsx", ".csv", ".ods"],
    "Presentations":[".ppt", ".pptx", ".odp"],
    "Images":      [".jpg", ".jpeg", ".png", ".gif", ".bmp", ".svg",
                    ".webp", ".tiff", ".ico"],
    "Videos":      [".mp4", ".avi", ".mkv", ".mov", ".wmv", ".flv", ".webm"],
    "Audio":       [".mp3", ".wav", ".aac", ".flac", ".ogg", ".wma"],
    "Archives":    [".zip", ".rar", ".7z", ".tar", ".gz", ".bz2"],
    "Code":        [".py", ".js", ".ts", ".html", ".css", ".java", ".c",
                    ".cpp", ".h", ".json", ".xml", ".yaml", ".yml", ".sh"],
    "Executables": [".exe", ".msi", ".deb", ".dmg", ".apk"],
    "Fonts":       [".ttf", ".otf", ".woff", ".woff2"],
    "Other":       [],           # catch-all (no extensions listed)
}


def load_rules(path: str) -> dict[str, list[str]]:
    """Load custom rules from a JSON file (folder → [extensions])."""
    with open(path, encoding="utf-8") as f:
        data = json.load(f)
    # Normalise extensions to lowercase with leading dot
    return {
        folder: [e if e.startswith(".") else f".{e}" for e in exts]
        for folder, exts in data.items()
    }


def extension_to_folder(ext: str, rules: dict[str, list[str]]) -> str:
    ext = ext.lower()
    for folder, exts in rules.items():
        if ext in exts:
            return folder
    return "Other"


# ─── Organisation Strategies ──────────────────────────────

def dest_by_type(file: Path, rules: dict) -> Path:
    folder = extension_to_folder(file.suffix, rules)
    return file.parent / folder / file.name


def dest_by_date(file: Path, _rules: dict) -> Path:
    mtime = datetime.fromtimestamp(file.stat().st_mtime)
    folder = mtime.strftime("%Y-%m")          # e.g. 2024-09
    return file.parent / folder / file.name


def dest_by_name(file: Path, _rules: dict) -> Path:
    first = file.name[0].upper()
    folder = first if first.isalpha() else "#"
    return file.parent / folder / file.name


STRATEGIES = {
    "type": dest_by_type,
    "date": dest_by_date,
    "name": dest_by_name,
}


# ─── Core Logic ───────────────────────────────────────────

def collect_files(directory: Path) -> list[Path]:
    """Return all files directly inside directory (non-recursive)."""
    return [p for p in directory.iterdir() if p.is_file()]


def organise(
    directory: Path,
    strategy_fn,
    rules: dict,
    dry_run: bool,
    log: logging.Logger,
) -> tuple[int, int]:
    """Move files. Returns (moved_count, skipped_count)."""
    files = collect_files(directory)
    moved = skipped = 0

    if not files:
        log.info("No files found in the directory.")
        return moved, skipped

    prefix = "[DRY-RUN] " if dry_run else ""

    for file in sorted(files):
        dest = strategy_fn(file, rules)

        if dest == file:
            log.debug(f"  SKIP (same location): {file.name}")
            skipped += 1
            continue

        if dest.exists():
            # Avoid overwrite: append a counter suffix
            stem, suffix = dest.stem, dest.suffix
            counter = 1
            while dest.exists():
                dest = dest.parent / f"{stem}_{counter}{suffix}"
                counter += 1
            log.warning(f"  Name conflict — renamed to: {dest.name}")

        log.info(f"  {prefix}MOVE  {file.name}  →  {dest.relative_to(directory)}")

        if not dry_run:
            dest.parent.mkdir(parents=True, exist_ok=True)
            shutil.move(str(file), str(dest))

        moved += 1

    return moved, skipped


# ─── CLI ──────────────────────────────────────────────────

def build_parser() -> argparse.ArgumentParser:
    p = argparse.ArgumentParser(
        description="Hira Sarwar — File Organizer Script"
    )
    p.add_argument("directory",
                   help="Path to the folder to organise")
    p.add_argument("--by", choices=["type", "date", "name"], default="type",
                   help="Organisation strategy (default: type)")
    p.add_argument("--rules",
                   help="Path to a custom rules JSON file")
    p.add_argument("--dry-run", action="store_true",
                   help="Preview actions without moving any files")
    p.add_argument("--log", default="organizer.log",
                   help="Log file path (default: organizer.log)")
    return p


def main():
    print(__doc__)
    args = build_parser().parse_args()

    log = setup_logging(args.log)
    log.info("=" * 60)
    log.info("Developer : Hira Sarwar")
    log.info("Task      : File Organizer Script")
    log.info(f"Strategy  : {args.by}")
    log.info(f"Directory : {args.directory}")
    log.info(f"Dry-run   : {args.dry_run}")
    log.info("=" * 60)

    directory = Path(args.directory).resolve()
    if not directory.is_dir():
        log.error(f"'{directory}' is not a valid directory.")
        sys.exit(1)

    # Load rules
    if args.rules:
        try:
            rules = load_rules(args.rules)
            log.info(f"Loaded custom rules from: {args.rules}")
        except (json.JSONDecodeError, FileNotFoundError) as e:
            log.error(f"Failed to load rules: {e}")
            sys.exit(1)
    else:
        rules = DEFAULT_RULES
        log.info("Using default file-type rules.")

    strategy_fn = STRATEGIES[args.by]

    if args.dry_run:
        log.info("⚠  DRY-RUN MODE — no files will be moved.")

    moved, skipped = organise(directory, strategy_fn, rules, args.dry_run, log)

    log.info("-" * 60)
    log.info(f"Done. Moved: {moved} | Skipped (already in place): {skipped}")
    if args.dry_run:
        log.info("Run without --dry-run to apply changes.")

    print(f"\n  Log saved to: {args.log}")


if __name__ == "__main__":
    main()
