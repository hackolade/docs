---
description: Hackolade Studio generates PostgreSQL DDL for databases, tables, indexes, constraints, functions and procedures, to export or apply.
seoTitle: Generate PostgreSQL DDL from a data model
image: lib/PostgreSQL DDL forward-engineering.png
---
# PostgreSQL DDL

Hackolade dynamically generates the DDL script to create databases, tables, columns and their data types, indexes and constraints for the structure created with the application, as well as functions and procedures.

The script can also be exported to the file system via the menu Tools > Forward-Engineering, or via the [Command-Line Interface](CommandLineInterface.md).

![PostgreSQL DDL forward-engineering](<lib/PostgreSQL DDL forward-engineering.png>)

If you store documents in JSON or JSONB columns, Hackolade allows for the schema design of those documents. However, the corresponding JSON structure is **not** forward-engineered in the DDL script, but is useful for developers, analysts and designers.

## Default values of columns

For a column of a text, date and time, `uuid` or `inet` type, Hackolade Studio writes the Default property in the DDL script as you typed it when it looks like SQL: a SQL value keyword such as `CURRENT_TIMESTAMP`, or a value that starts with a function call, an opening parenthesis or a single quote. Any other value is written between single quotes:

| Default property | DDL script |
| --- | --- |
| `active` | `DEFAULT 'active'` |
| `now() + interval '1 day'` | `DEFAULT now() + interval '1 day'` |
| `(CURRENT_DATE + 30)` | `DEFAULT (CURRENT_DATE + 30)` |
| `'version()'` | `DEFAULT 'version()'` |

To force an expression, wrap it in parentheses: without them, `CURRENT_DATE + 30` is written as a text. To force a text, type it with its single quotes: without them, `version()` is written as a call to the function.
