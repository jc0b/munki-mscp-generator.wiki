## Basic Configuration

> [!NOTE]
> This is the default configuration for munki-mscp-generator if no configuration file is specified.

This configuration:
* Uses the title of the rule as the Munki display name
* Uses the discussion section of a rule as the description
* Sets the Munki item category to "Compliance"

```yaml
---
fields_from_rule:
  display_name: "title"
  description: "discussion"
static_fields:
  category: "Compliance"
metadata:
  created_by: "munki-mscp-generator"
  creation_date: "today"

```
