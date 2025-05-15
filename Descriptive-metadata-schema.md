# Item record
Available fields:
-  alternative: String (multiple-values)
-  basis_of_record: String (multiple-values)
-  bibliographic_citation: String (multiple-values)
-  conforms_to: String (multiple-values)
-  contributor: String (multiple-values)
-  coverage: String (multiple-values)
-  created: String (multiple-values)
-  creator: String (multiple-values)
-  date: String (multiple-values)
-  description: String (multiple-values)
-  display_date: String (multiple-values)
-  download_link:String (multiple-values)
-  end_date: String (single-value)
-  explicit: true|false
-  extent: String (multiple-values)
-  format: String (multiple-values)
-  format_physical: String (multiple-values)
-  has_format: String (multiple-values)
-  has_part: String (multiple-values)
-  has_version: String (multiple-values)
-  identifier: String! (single-value) REQUIRED UNIQUE
-  is_format_of: String (multiple-values)
-  is_part_of: String (multiple-values)
-  is_version_of: String (multiple-values)
-  language: String (multiple-values)
-  license: String (multiple-values)
-  location: String (multiple-values)
-  medium: String (multiple-values)
-  other_identifier: String (multiple-values)
-  provenance: String (multiple-values)
-  publisher: String (multiple-values)
-  references: String (multiple-values)
-  relation: String (multiple-values)
-  repository: String (multiple-values)
-  rights_holder: String (multiple-values)
-  rights: String (multiple-values)
-  source: String (multiple-values)
-  spatial: String (multiple-values)
-  start_date: String (single-value)
-  subject: String (multiple-values)
-  tags: String (multiple-values)
-  temporal: String (multiple-values)
-  title: String! (single-value) REQUIRED
-  type: String (multiple-values)

---

# Collection record
Available fields:
-  bibliographic_citation: String (multiple-values)
-  creator: String (multiple-values)
-  description: String (multiple-values)
-  display_date: String (multiple-values)
-  end_date: String (single-value)
-  explicit_content: true|false
-  identifier: String! (single-value) REQUIRED UNIQUE
-  is_part_of: String (multiple-values)
-  language: String (multiple-values)
-  location: String (multiple-values)
-  provenance: String (multiple-values)
-  relation: String (multiple-values)
-  rights_holder: String (multiple-values)
-  rights: String (multiple-values)
-  source: String (multiple-values)
-  spatial: String (multiple-values)
-  start_date: String (single-value)
-  subject: String (multiple-values)
-  title: String! (single-value) REQUIRED

---

# Usage notes

An item is a single object but it can have multiple images (like book pages)

A collection can contain item(s) and/or other collection(s) 

---

Metadata must be in ".csv" format.

Accordingly, any values that contain commas should be wrapped in double quotes. As in:
"This value, has an unnecessary comma"

Filename for Collection metadata should end in "_collection_metadata.csv"

Filename for Item metadata should end in "_archive_metadata.csv"

It's helpful to prefix these filenames with something like the date and collection identifier but that isn't required.

---

identifier field must be unique

---

For fields that hold multiple values, values should be separated using "double-pipes" `||` as delimiters

---

For both record types (Item/Collection), these fields are required:
- identifier
- title

---

For both record types (Item/Collection), these fields:
- start_date
- end_date

...must conform to one of the following date formats:
- yyyy/MM/dd HH:mm:ss
- yyyy/MM/dd
- yyyy/MM
- yyyy/M
- yyyy-MM-dd HH:mm:ss
- yyyy-MM-dd
- yyyy-MM
- yyyy-M
- yyyyMM
- yyyy
- epoch_millis


