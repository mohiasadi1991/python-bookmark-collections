import json
from pathlib import Path
from datetime import datetime
from urllib.parse import urlparse

DATA_FILE = Path("bookmarks.json")


def load_bookmarks():
  if not DATA_FILE.exists():
      return []

  try:
      data = json.loads(DATA_FILE.read_text(encoding="utf-8"))
      return data if isinstance(data, list) else []
  except (OSError, json.JSONDecodeError):
      print("Could not load bookmark data.")
      return []


def save_bookmarks(bookmarks):
  DATA_FILE.write_text(
      json.dumps(bookmarks, indent=4, ensure_ascii=False),
      encoding="utf-8"
  )


def add_bookmark(bookmarks):
  print("\n=== Add Bookmark ===")

  title = input("Website title: ").strip()
  url = input("Website URL: ").strip()
  category = input("Category: ").strip() or "General"

  if not title or not url:
      print("Title and URL cannot be empty.")
      return

  parsed = urlparse(url)

  if parsed.scheme not in ("http", "https") or not parsed.netloc:
      print("Please enter a valid HTTP or HTTPS URL.")
      return

  bookmark = {
      "id": max(
          (item.get("id", 0) for item in bookmarks
           if isinstance(item.get("id"), int)),
          default=0
      ) + 1,
      "title": title,
      "url": url,
      "category": category,
      "created_at": datetime.now().strftime("%Y-%m-%d %H:%M")
  }

  bookmarks.append(bookmark)
  save_bookmarks(bookmarks)

  print("Bookmark saved successfully!")


def show_bookmarks(bookmarks):
  if not bookmarks:
      print("\nNo bookmarks found.")
      return

  print("\n=== Your Bookmarks ===")

  for item in bookmarks:
      print(f"\nID: {item['id']}")
      print(f"Title: {item['title']}")
      print(f"URL: {item['url']}")
      print(f"Category: {item['category']}")
      print(f"Saved: {item['created_at']}")
      print("-" * 40)


def search_bookmarks(bookmarks):
  keyword = input("Search title, URL or category: ").strip().lower()

  if not keyword:
      print("Search keyword cannot be empty.")
      return

  results = [
      item for item in bookmarks
      if keyword in item["title"].lower()
      or keyword in item["url"].lower()
      or keyword in item["category"].lower()
  ]

  print(f"\nFound {len(results)} result(s).")
  show_bookmarks(results)


def filter_by_category(bookmarks):
  category = input("Enter category: ").strip().lower()

  results = [
      item for item in bookmarks
      if item["category"].lower() == category
  ]

  print(f"\nFound {len(results)} bookmark(s).")
  show_bookmarks(results)


def delete_bookmark(bookmarks):
  show_bookmarks(bookmarks)

  if not bookmarks:
      return

  try:
      bookmark_id = int(input("\nEnter bookmark ID to delete: "))
  except ValueError:
      print("Please enter a valid number.")
      return

  updated = [
      item for item in bookmarks
      if item["id"] != bookmark_id
  ]

  if len(updated) == len(bookmarks):
      print("Bookmark not found.")
      return

  bookmarks[:] = updated
  save_bookmarks(bookmarks)

  print("Bookmark deleted successfully!")


def show_statistics(bookmarks):
  categories = {}

  for item in bookmarks:
      category = item["category"]
      categories[category] = categories.get(category, 0) + 1

  print("\n=== Bookmark Statistics ===")
  print(f"Total bookmarks: {len(bookmarks)}")

  for category, count in sorted(categories.items()):
      print(f"{category}: {count}")


def main():
  bookmarks = load_bookmarks()

  while True:
      print("\n=== Bookmark Collections ===")
      print("1. Add bookmark")
      print("2. View all bookmarks")
      print("3. Search bookmarks")
      print("4. Filter by category")
      print("5. Delete bookmark")
      print("6. View statistics")
      print("7. Exit")

      choice = input("\nChoose an option: ").strip()

      if choice == "1":
          add_bookmark(bookmarks)
      elif choice == "2":
          show_bookmarks(bookmarks)
      elif choice == "3":
          search_bookmarks(bookmarks)
      elif choice == "4":
          filter_by_category(bookmarks)
      elif choice == "5":
          delete_bookmark(bookmarks)
      elif choice == "6":
          show_statistics(bookmarks)
      elif choice == "7":
          print("Goodbye!")
          break
      else:
          print("Invalid choice. Try again.")


if __name__ == "__main__":
  main()
