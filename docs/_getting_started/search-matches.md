---
title: Search matchers
description: Every predicate Ransack provides, with case sensitivity, wildcards, enums
  and attribute types.
nav_order: 6
---

List of all possible predicates


| Predicate | Description | Notes |
| ------------- | ------------- |-------- |
| `*_eq`  | equal  | |
| `*_eq_any`  | equal to any of the provided values  | |
| `*_not_eq` | not equal | |
| `*_matches` | matches with `LIKE` | e.g. `q[email_matches]=%@gmail.com`|
| `*_does_not_match` | does not match with `LIKE` | |
| `*_matches_any` | Matches any | |
| `*_matches_all` | Matches all  | |
| `*_does_not_match_any` | Does not match any | |
| `*_does_not_match_all` | Does not match all | |
| `*_lt` | less than | |
| `*_lteq` | less than or equal | |
| `*_gt` | greater than | |
| `*_gteq` | greater than or equal | |
| `*_present` | not null and not empty | Example: `q[name_present]=1`. On string columns, SQL: `col IS NOT NULL AND col != ''`. On other column types the empty-string half is dropped, giving `col IS NOT NULL` |
| `*_blank` | is null or empty | On string columns, SQL: `col IS NULL OR col = ''`. On other column types, `col IS NULL` |
| `*_null` | is null | |
| `*_not_null` | is not null | |
| `*_in` | match any values in array | e.g. `q[name_in][]=Alice&q[name_in][]=Bob` |
| `*_not_in` | match none of values in array | |
| `*_lt_any` | Less than any |  SQL: `col < value1 OR col < value2` |
| `*_lteq_any` | Less than or equal to any | |
| `*_gt_any` | Greater than any | |
| `*_gteq_any` | Greater than or equal to any | |
| `*_lt_all` | Less than all | SQL: `col < value1 AND col < value2` |
| `*_lteq_all` | Less than or equal to all | |
| `*_gt_all` | Greater than all | |
| `*_gteq_all` | Greater than or equal to all | |
| `*_not_eq_all` | none of values in a set | |
| `*_start` | Starts with | SQL: `col LIKE 'value%'` |
| `*_not_start` | Does not start with | |
| `*_start_any` | Starts with any of | |
| `*_start_all` | Starts with all of | |
| `*_not_start_any` | Does not start with any of | |
| `*_not_start_all` | Does not start with all of | |
| `*_end` | Ends with | SQL: `col LIKE '%value'` |
| `*_not_end` | Does not end with | |
| `*_end_any` | Ends with any of | |
| `*_end_all` | Ends with all of | |
| `*_not_end_any` | Does not end with any of | |
| `*_not_end_all` | Does not end with all of | |
| `*_cont` | Contains value | SQL: `col LIKE '%value%'` |
| `*_cont_any` | Contains any of | |
| `*_cont_all` | Contains all of | |
| `*_not_cont` | Does not contain |
| `*_not_cont_any` | Does not contain any of | |
| `*_not_cont_all` | Does not contain all of | |
| `*_i_cont` | Contains value, ignoring case | SQL: `LOWER(col) LIKE '%value%'`, or `col ILIKE '%value%'` on PostgreSQL |
| `*_i_cont_any` | Contains any of values with case insensitive | |
| `*_i_cont_all` | Contains all of values with case insensitive | |
| `*_not_i_cont` | Does not contain with case insensitive |
| `*_not_i_cont_any` | Does not contain any of values with case insensitive | |
| `*_not_i_cont_all` | Does not contain all of values with case insensitive | |
| `*_i_start` | Starts with value, ignoring case | SQL: `LOWER(col) LIKE 'value%'`, or `col ILIKE 'value%'` on PostgreSQL |
| `*_i_start_any` | Starts with any of values, ignoring case | |
| `*_i_start_all` | Starts with all of values, ignoring case | |
| `*_not_i_start` | Does not start with, ignoring case | |
| `*_not_i_start_any` | Does not start with any of values, ignoring case | |
| `*_not_i_start_all` | Does not start with all of values, ignoring case | |
| `*_i_end` | Ends with value, ignoring case | SQL: `LOWER(col) LIKE '%value'`, or `col ILIKE '%value'` on PostgreSQL |
| `*_i_end_any` | Ends with any of values, ignoring case | |
| `*_i_end_all` | Ends with all of values, ignoring case | |
| `*_not_i_end` | Does not end with, ignoring case | |
| `*_not_i_end_any` | Does not end with any of values, ignoring case | |
| `*_not_i_end_all` | Does not end with all of values, ignoring case | |
| `*_i_matches` | Matches a `LIKE` pattern, ignoring case | SQL: `LOWER(col) LIKE 'pattern'`, or `col ILIKE 'pattern'` on PostgreSQL |
| `*_i_matches_any` | Matches any of the `LIKE` patterns, ignoring case | |
| `*_i_matches_all` | Matches all of the `LIKE` patterns, ignoring case | |
| `*_not_i_matches` | Does not match a `LIKE` pattern, ignoring case | |
| `*_not_i_matches_any` | Does not match any of the `LIKE` patterns, ignoring case | |
| `*_not_i_matches_all` | Does not match all of the `LIKE` patterns, ignoring case | |
| `*_length_eq` | string length equals | SQL: `LENGTH(col) = value` |
| `*_length_lt` | string length less than | |
| `*_length_lteq` | string length less than or equal | |
| `*_length_gt` | string length greater than | |
| `*_length_gteq` | string length greater than or equal | |
| `*_true` | is true | |
| `*_false` | is false | |


See full list: https://github.com/activerecord-hackery/ransack/blob/main/lib/ransack/locale/en.yml#L16

## Searching by string length

The `length_*` predicates compare the length of a column rather than its
contents, which saves reaching for a ransacker for something this common:

```ruby
Person.ransack(name_length_lteq: 3).result.to_sql
# ... WHERE LENGTH("people"."name") <= 3

Person.ransack(name_length_gt: 10).result
```

The function used depends on the backend: `CHAR_LENGTH` on PostgreSQL and
MySQL, `LENGTH` elsewhere. Both count characters rather than bytes for text
columns.

## Case sensitivity

`cont`, `start`, `end` and `matches` compare with `LIKE` and mean what the
database's `LIKE` means. On PostgreSQL that is a case-sensitive match; on MySQL
and SQLite `LIKE` is case-insensitive for the default collations, and Ransack
does not change that. The `i_` forms (`i_cont`, `i_start`, `i_end`, `i_matches`, their
`not_` opposites and their `_any` / `_all` variants) are case-insensitive
everywhere: they use `ILIKE` on PostgreSQL and `LOWER(col) LIKE lowercased
value` elsewhere.

```ruby
Person.ransack(name_cont: 'Ric').result.to_sql
# PostgreSQL: ... WHERE "people"."name" LIKE '%Ric%' ESCAPE '\'
Person.ransack(name_i_cont: 'Ric').result.to_sql
# PostgreSQL: ... WHERE "people"."name" ILIKE '%ric%' ESCAPE '\'
# SQLite:     ... WHERE LOWER("people"."name") LIKE '%ric%' ESCAPE '\'
```

Before Ransack 6.0, every `LIKE` on PostgreSQL was rendered as `ILIKE`, so
`cont` and `i_cont` behaved the same there, and `start` and `end` ignored case
too. If your application relied on that, switch those searches to `i_cont`,
`i_start`, `i_end` and `i_matches`.

A custom predicate declared with `case_insensitive: true` gets the same
treatment, and so does a ransacker: the whole expression is wrapped in
`LOWER()`, not only plain columns.
## Wildcards in `LIKE` predicates

The `LIKE`-based predicates — `cont`, `start`, `end`, their `i_`, `not_` and
`_any` / `_all` variants — treat the search term as a literal string, not as a
pattern. `%` and `_` in a user's input are escaped, and Ransack emits an
explicit `ESCAPE` clause so that escaping is honoured on every backend:

```ruby
Person.ransack(name_cont: "50%").result.to_sql
# => SELECT "people".* FROM "people" WHERE "people"."name" LIKE '%50\%%' ESCAPE '\'
```

This finds names containing the literal text `50%`, rather than names
containing `50` followed by anything.

To match with a pattern of your own, use `matches`, which passes the value
through unescaped:

```ruby
Person.ransack(email_matches: "%@example.com").result
```

`i_matches` is the same pattern match ignoring case, for patterns where
`i_cont` cannot help because it would escape the `%` and `_` you put there
on purpose:

```ruby
Person.ransack(name_i_matches: "%upvc%pipe%").result
```

<div class="info custom-block" markdown="1">
<p class="custom-block-title">Note</p>

Before Ransack 5.0 the escaping was applied only on MySQL and PostgreSQL, and
no `ESCAPE` clause was emitted. On SQLite and other backends a `%` or `_` in the
search term acted as a wildcard. See
[#1581](https://github.com/activerecord-hackery/ransack/issues/1581).
</div>

## Searching `enum` attributes

An Active Record `enum` can be searched by its label rather than its underlying
value. Ransack casts the label before building the query:

```ruby
class Person < ApplicationRecord
  enum :temperament, { sanguine: 1, choleric: 2, melancholic: 3, phlegmatic: 4 }
end

Person.ransack(temperament_eq: 'choleric').result.to_sql
# ... WHERE "people"."temperament" = 2

Person.ransack(temperament_in: ['sanguine', 'choleric']).result.to_sql
# ... WHERE "people"."temperament" IN (1, 2)
```

This means a select built from `Person.temperaments.keys` can be posted
straight back to Ransack without translating the labels yourself.

## Attribute types

A search value is cast by the model's attribute type before it reaches the
query, so `'2020-05-31'` becomes a `Date` for a date column and `'1'` becomes
`true` for a boolean one. The type comes from the Attributes API, not the
schema, so a column redeclared with `attribute` is cast the way the model
declares it:

```ruby
class Event < ApplicationRecord
  attribute :starts_on, :datetime   # a date column, treated as a datetime
end

Event.ransack(starts_on_gteq: Time.utc(2020, 5, 31, 21, 57)).result.to_sql
# ... WHERE "events"."starts_on" >= '2020-05-31 21:57:00'
```

A `Date` given for a datetime column means midnight in `Time.zone`, whatever
the server's system time zone is. Before Ransack 6.0 both of these followed
the schema column and the system zone instead.

Rails' date and time selects submit a value in pieces, `created_at(1i)` for
the year through `created_at(6i)` for the second, and Ransack folds them back
into one value the way Active Record does. The pieces come from the query
string, so a malformed one is dropped rather than raised on: a key with no
position, a position outside 1 to 16, or a piece for an attribute that was
also given whole. Before Ransack 4.4.2 an out-of-range position was used as
an array index, so a crafted request could make the server allocate an array
of any size (GHSA-vxc9-rm8f-p56j).

## Negative predicates on collections

On a `has_many`, `has_and_belongs_to_many` or `has_many :through`
association, a negative predicate (`not_eq`, `not_cont`, `not_in`, `not_start`
and the rest) means *no associated record matches the positive form*. It is
built as a correlated subquery rather than a join:

```ruby
Person.ransack(articles_title_not_eq: 'Draft').result.to_sql
# ... WHERE "people"."id" NOT IN (
#       SELECT "articles"."person_id" FROM "articles"
#       WHERE "articles"."person_id" = "people"."id"
#         AND NOT ("articles"."title" != 'Draft'))
```

That selects people none of whose articles is titled `Draft`, including people
with no articles. A join would instead select people who have *at least one*
article with a different title, which is a different question; ask it with a
scope or a ransacker if you need it.

Each negative condition gets its own subquery, so `articles_title_not_eq:
'Draft', articles_body_not_cont: 'spam'` selects people with no `Draft`
article and no article mentioning `spam`. The search can be evaluated as often
as you like; Ransack 6.0.0 raised `NoMethodError` on a second negative
condition on the same collection, and on a second call to `result` (#1745).

The subquery reaches the same records the association does. It keeps the
association's own conditions: the type column of a polymorphic (`as:`) or
STI association, the association's scope and the target's default scope. It
correlates on the association's keys, so an association with a `primary_key:`
option is tested on that column rather than on `id`. Before Ransack 6.1 the
subquery dropped those conditions, so a note on another model with the same
id, or a comment hidden by a default scope, still excluded the record
(#1747).

The join for the collection is dropped only when nothing else in the search
reads it. A sort on the collection (`s: 'articles_title asc'`), or a condition
or sort on an association nested under it (`articles_comments_body_eq`), keeps
the join alongside the subquery. As with any sort on a `has_many`, a record
then appears once per associated row. Before Ransack 6.1 the join was
dropped anyway and the query failed (#1749).

Evaluating a search doesn't change it, so you can add a condition or a sort
after calling `result` and evaluate it again:

```ruby
search = Person.ransack(articles_title_not_eq: 'Draft')
search.result            # the first page
search.sorts = 'articles_title asc'
search.result            # same as building it with the sort up front
```

Before Ransack 6.1 the second query referenced a join the first evaluation
had dropped (#1750). The joins are chosen from the search as it stands when
it is evaluated, so a sort or condition you clear takes its join with it
rather than leaving one behind to repeat records.

`not_null` is the exception: `articles_title_not_null: true` means *at least
one* associated record has a value (`"people"."id" IN (SELECT ... WHERE
"articles"."title" IS NOT NULL)`), so it excludes people with no articles.

On a `belongs_to` or `has_one` the predicate is a plain condition on the
joined table, `"people"."name" != 'x'` after a `LEFT OUTER JOIN`. A record
with no associated record has `NULL` there, and `NULL != 'x'` is not true, so
it is excluded; add `_or_parent_id_null` style logic or a scope if you want
those included.
