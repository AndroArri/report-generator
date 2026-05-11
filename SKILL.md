---
name: report-generator
description: Use when user needs to run tests and generate HTML reports with embedded CSS, JavaScript iterations, and variable placeholders for data binding. Handles entity relationships (1:N, N:N), manages user preferences per test slug, and executes/generates test scripts as needed.
version: 1.0.0
author: Andrea Arrighini
license: MIT
metadata:
    tags: [report, html, template, preferences, test]
    related_skills: [auto-test-generator, skill-creator]
---
# Report Generator Skill

This skill creates reusable HTML report templates that can be populated with data from test script outputs. It generates self-contained HTML files with embedded CSS, JavaScript for data iteration/rendering using template literals, and {{variabile}} placeholders for variable substitution. The skill can also execute test scripts to generate the data for report population.

## When to Use

- Creating HTML reports from test script outputs
- Generating templates that need to handle nested data structures
- Building reports that must work without external dependencies (CSS/JS)
- When you want to save user preferences for consistent report styling
- When you need to execute tests and automatically populate reports with results

## How It Works

1. **Preference Handling**: Manages user choices (style, complexity) per test slug in JSON
2. **Test Script Management**: Checks for existing test scripts; if missing, prompts user for requirements and generates one
3. **Style Configuration**: Generates HTML with embedded CSS block (zero dependencies)
4. **Entity Analysis**: Investigates data entities and relationships (1:N, N:N) from test output
5. **Template Creation**: Builds HTML with JavaScript template literals for iterations
6. **Placeholder Insertion**: Adds {{variabile}} syntax for data binding
7. **Test Execution**: Runs the test script and captures output
8. **Result Injection**: Injects test output into the HTML template via placeholders

## Core Features

- **Zero Dependency Output**: Generated HTML works when opened directly in browser
- **Relationship Handling**: Supports both 1:N and N:N entity relationships
- **Configurable Complexity**: User-selectable JS iteration complexity levels
- **Preference Persistence**: Remembers user choices via slug-based JSON storage
- **Variable Placeholders**: Uses {{variabile}} format for safe substitution
- **Test Orchestration**: Can execute test scripts and populate reports with results
- **Auto-generation**: Generates test scripts when none exist for a slug

## Output Structure

Generated reports include:
- Embedded CSS in `<style>` tag
- Structural HTML with containers for data
- JavaScript section with:
  - Data parsing functions (to process test script output)
  - Iteration logic (template literals)
  - Placeholder replacement mechanism
  - Relationship handling (nested iterations)
- {{variabile}} placeholders throughout for data injection

## Preference Management

The skill maintains `path/to/skills/report_preferences.json` with structure:
```json
{
  "slug_name": {
    "style": "embedded_css",
    "complexity": "medium",
    "last_used": "timestamp",
    "test_script": "path/to/test/script"
  }
}
```

Preference resolution follows:
1. If slug exists in JSON → use saved preferences
2. If slug exists but user requests changes → confirm overwrite
3. If slug doesn't exist and user unspecified → use last test's preferences
4. If slug doesn't exist and user specified → save as new entry

## Usage

Invoke with a prompt like:
"Run test for user order data and generate report with slug 'test_user_orders'"

The skill will:
1. Check for existing preferences for the slug
2. Request missing preferences (style, complexity) per user flow
3. Check for existing test script associated with the slug
4. If test script exists → execute it
5. If test script doesn't exist → prompt user for test requirements and generate one
6. Capture test script output
7. Generate HTML template with embedded CSS and JavaScript iterations
8. Inject test output into template via {{variabile}} placeholders
9. Save/update preferences in JSON file
10. Output the generated HTML report file path

## Customization Points

Users can modify:
- CSS styling in the embedded `<style>` block
- JavaScript iteration logic
- Placeholder names (though {{variabile}} is standard)
- Container IDs/classes for specific data binding
- Test script generation parameters

## Example Workflow

```
# User requests:
"Run test for API response with users and their posts, slug 'blog_dashboard'"

# Skill flow:
1. Checks /path/to/skill/report_preferences.json for 'blog_dashboard'
2. Not found → asks for style preference (user chooses embedded CSS)
3. Asks for complexity level (user chooses medium)
4. Checks for existing test script for 'blog_dashboard' → not found
5. Prompts user: "What information should the test script collect and output?"
6. User describes: "I need user count, total posts, and list of recent posts"
7. Skill generates test script that outputs JSON with those fields
8. Skill executes test script and captures JSON output
9. Skill generates blog_dashboard_report.html
10. Skill injects test output into template: {{user_count}}, {{total_posts}}, etc.
11. Saves preferences: {"blog_dashboard": {"style": "embedded_css", "complexity": "medium", "test_script": "/path/to/generated/test.sh"}}
```

## Files Created

- `<slug>_report.html` - The generated HTML report
- `/path/to/skill/report_preferences.json` - Persistent user preferences
- `<slug>_test.sh` or `<slug>_test.py` - Generated test script (when needed)

## Verification

To verify generated report:
1. Open HTML file in browser - should display populated data
2. Check source for embedded CSS (no @import or link tags)
3. Verify JavaScript uses template literals (`` `...` ``)
4. Confirm presence of {{variabile}} placeholders with actual data
5. Check that preferences were saved correctly
6. Verify test script executed successfully

## Common Pitfalls

- **External Dependencies**: Forgetting to check for @import/link in CSS
- **Complexity Mismatch**: Generating JS too simple/complex for user needs
- **Placeholder Errors**: Using wrong syntax (must be {{variabile}})
- **Preference Conflicts**: Not following slug-based resolution rules
- **Relationship Handling**: Incorrectly implementing 1:N vs N:N iterations
- **Test Script Failure**: Not handling test script execution errors gracefully
- **Data Mismatch**: Template placeholders not matching test script output keys

## Verification Checklist

- [ ] Generated HTML contains embedded CSS in `<style>` tag
- [ ] No external CSS/JS dependencies (@import, link, script src)
- [ ] JavaScript uses template literals for iterations
- [ ] Placeholders follow {{variabile}} format with actual injected data
- [ ] Entity relationships handled appropriately in JS
- [ ] Preferences saved/loaded per slug per defined rules
- [ ] Output file named correctly (<slug>_report.html)
- [ ] Skill handles missing preferences via user prompting
- [ ] Test script executed and output captured successfully
- [ ] Template placeholders replaced with actual test output values

## One-Shot Recipes

### Basic User/Order Report
"Run test for users with their orders and generate report, slug 'user_orders'"

### Complex Product Catalog
"Execute test for product catalog with categories/tags, slug 'catalog_v2', prefer minimal complexity"

### API Response Viewer
"Run API test and generate report for viewing raw responses, slug 'api_debug', use high complexity JS"

---
