# DB Spec Template

<!--
One file per table (or per migration). Commit this before writing the migration script.
Tip: agree on nullability and defaults here — retrofitting them is painful.
-->

## Table: xxx

## Columns
- id BIGINT PK
- ... (type / default / nullability / notes)

## Constraints
- UNIQUE(...)
- FK ...

## Indexes
- idx_xxx (col1, col2)

## Migration
- defaults/backfill
- rollback plan
