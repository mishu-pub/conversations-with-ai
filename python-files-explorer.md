first we have a find duplicates.py

```
import os
import hashlib
from collections import defaultdict

def hash_file(path, block_size=65536):
    hasher = hashlib.sha256()
    try:
        with open(path, 'rb') as file:
            while chunk := file.read(block_size):
                hasher.update(chunk)
        return hasher.hexdigest()
    except Exception as e:
        print(f"Could not hash file {path}: {e}")
        return None

def find_duplicates(root_path):
    hash_map = defaultdict(list)

    for dirpath, _, filenames in os.walk(root_path):
        for fname in filenames:
            full_path = os.path.join(dirpath, fname)
            file_hash = hash_file(full_path)
            if file_hash:
                hash_map[file_hash].append(full_path)

    duplicates = {h: files for h, files in hash_map.items() if len(files) > 1}
    return duplicates

def print_duplicates(duplicates):
    if not duplicates:
        print("No duplicates found.")
        return

    print("Duplicate files found:\n")
    for i, (h, files) in enumerate(duplicates.items(), start=1):
        print(f"Group {i}:")
        for file in files:
            print(f"  {file}")
        print()

if __name__ == "__main__":
    import sys

    if len(sys.argv) != 2:
        print("Usage: python find_duplicates.py <path_to_scan>")
        sys.exit(1)

    path_to_scan = sys.argv[1]
    if not os.path.isdir(path_to_scan):
        print(f"The path '{path_to_scan}' is not a valid directory.")
        sys.exit(1)

    duplicates = find_duplicates(path_to_scan)
    print_duplicates(duplicates)
```



Then we have a organize by date .py

```
import os
import shutil
from datetime import datetime

def get_creation_date(path):
    """
    Returns the creation date of a file.
    On Unix, returns last metadata change time if birth time isn't available.
    """
    if os.name == 'nt':  # Windows
        return datetime.fromtimestamp(os.path.getctime(path))
    else:  # Unix/Linux/Mac
        stat = os.stat(path)
        try:
            return datetime.fromtimestamp(stat.st_birthtime)
        except AttributeError:
            return datetime.fromtimestamp(stat.st_mtime)

def organize_files_by_date(source_dir, target_dir):
    if not os.path.isdir(source_dir):
        print(f"Error: {source_dir} is not a valid directory.")
        return

    for root, _, files in os.walk(source_dir):
        for fname in files:
            file_path = os.path.join(root, fname)
            try:
                date = get_creation_date(file_path)
                year = f"{date.year:04}"
                month = f"{date.month:02}"

                new_dir = os.path.join(target_dir, year, month)
                os.makedirs(new_dir, exist_ok=True)

                dest_path = os.path.join(new_dir, fname)

                # Avoid overwriting files with same name
                if os.path.exists(dest_path):
                    base, ext = os.path.splitext(fname)
                    count = 1
                    while os.path.exists(dest_path):
                        dest_path = os.path.join(new_dir, f"{base}_{count}{ext}")
                        count += 1

                shutil.copy2(file_path, dest_path)
                print(f"Copied: {file_path} -> {dest_path}")
            except Exception as e:
                print(f"Failed to process {file_path}: {e}")

if __name__ == "__main__":
    import sys

    if len(sys.argv) != 3:
        print("Usage: python organize_by_date.py <source_directory> <target_directory>")
        sys.exit(1)

    src = sys.argv[1]
    dst = sys.argv[2]

    organize_files_by_date(src, dst)
```


Then i told him i'm dealing with photos

organize photos_by_date.

```
import os
import hashlib
import shutil
from datetime import datetime
from PIL import Image
from PIL.ExifTags import TAGS

def get_photo_taken_date(path):
    try:
        with Image.open(path) as img:
            exif = img._getexif()
            if not exif:
                return None
            for tag, value in exif.items():
                tag_name = TAGS.get(tag)
                if tag_name == "DateTimeOriginal":
                    return datetime.strptime(value, "%Y:%m:%d %H:%M:%S")
    except Exception:
        return None
    return None

def get_file_hash(path):
    hasher = hashlib.sha256()
    try:
        with open(path, 'rb') as f:
            while chunk := f.read(65536):
                hasher.update(chunk)
        return hasher.hexdigest()
    except Exception as e:
        print(f"Failed to hash {path}: {e}")
        return None

def organize_photos(source_dir, target_dir):
    seen_hashes = set()

    for root, _, files in os.walk(source_dir):
        for fname in files:
            src_path = os.path.join(root, fname)
            if not fname.lower().endswith(('.jpg', '.jpeg', '.png')):
                continue

            file_hash = get_file_hash(src_path)
            if not file_hash or file_hash in seen_hashes:
                print(f"Skipping duplicate or unreadable: {src_path}")
                continue
            seen_hashes.add(file_hash)

            date_taken = get_photo_taken_date(src_path)
            if not date_taken:
                print(f"No EXIF date found, skipping: {src_path}")
                continue

            year = f"{date_taken.year:04}"
            month = f"{date_taken.month:02}"
            dest_dir = os.path.join(target_dir, year, month)
            os.makedirs(dest_dir, exist_ok=True)

            dest_path = os.path.join(dest_dir, fname)
            count = 1
            while os.path.exists(dest_path):
                base, ext = os.path.splitext(fname)
                dest_path = os.path.join(dest_dir, f"{base}_{count}{ext}")
                count += 1

            shutil.move(src_path, dest_path)
            print(f"Moved: {src_path} -> {dest_path}")

if __name__ == "__main__":
    import sys
    if len(sys.argv) != 3:
        print("Usage: python organize_photos_by_date.py <source_dir> <target_dir>")
        sys.exit(1)

    organize_photos(sys.argv[1], sys.argv[2])


```


I need a pip install pillow



