---
name: test-i18n
description: Test internationalization — language switching, translated content, URL locale prefixes, form labels, error messages, RTL support
category: i18n
chrome_tools:
  - navigate
  - screenshot
  - get_console_logs
  - get_page_content
  - get_page_metadata
  - click
  - evaluate_javascript
crystallizable: true
triggers:
  - "When multiple locale prefixes detected in routes (e.g., /en/, /es/, /fr/)"
  - "When language switcher or locale-related code detected in route manifest or source files"
---

# Skill: Test Internationalization (i18n)

Test that the application properly supports multiple languages: language switching, content translation, URL locale prefixes, form labels, error messages, and RTL layout (if applicable).

**Testing method**: Claude Chrome extension (primary). Trace is recorded for Playwright crystallization.

## Prerequisites

- `{run_dir}/routes.json` must exist
- Dev server must be running
- Chrome extension must be connected (`/chrome`)

## Detection

### Step 0: Detect i18n Support

Before running tests, detect if the app supports i18n:

1. Check route manifest for locale prefixes:
   - Routes like `/en/...`, `/es/...`, `/fr/...` → locale-prefixed routing
   - Routes like `/[locale]/...` → dynamic locale routing
2. Search for i18n configuration:
   - `next-intl`, `next-i18next`, `react-intl`, `i18next` in package.json
   - `i18n.ts`, `i18n.js`, `messages/`, `locales/`, `translations/` directories
   - `middleware.ts` with locale detection/redirect logic
3. Detect available locales:
   ```javascript
   // Check for locale links on the page
   JSON.stringify(Array.from(document.querySelectorAll('a[hreflang], [data-locale], .language-selector a, .locale-switcher a')).map(a => ({
     href: a.href,
     hreflang: a.getAttribute('hreflang'),
     text: a.textContent?.trim(),
     locale: a.getAttribute('data-locale')
   })))
   ```

If NO i18n support is detected, report "No internationalization detected" and exit with status SKIP.

## Steps

### Step 1: Identify Default and Available Locales

1. Navigate to the home page
2. Screenshot — look for language switcher/selector
3. Use `evaluate_javascript` to detect current locale:
   ```javascript
   JSON.stringify({
     htmlLang: document.documentElement.lang,
     url: window.location.pathname,
     localeFromURL: window.location.pathname.split('/')[1],
     metaLocale: document.querySelector('meta[property="og:locale"]')?.content
   })
   ```
4. Record the default locale (e.g., `en`)
5. Find all available locales from the language switcher or route manifest

### Step 2: Test Language Switching

For each available locale:

1. Find the language switcher (visually or via page content)
2. Click the target language option
3. Wait for page to update
4. Screenshot the page in the new language
5. **Assert**:
   - URL changed to include the new locale prefix (e.g., `/en/` → `/es/`)
   - Page content visually appears in the new language
   - `<html lang="...">` attribute updated to match
   - Language switcher shows the new language as active
6. Check `get_console_logs` for errors during language switch
7. **Record Trace**: Log the language switch action

### Step 3: Verify Content Translation

For each non-default locale, on the home page:

1. Use `get_page_content` to capture the translated page text
2. Screenshot for visual verification
3. **Assert**:
   - Main headings are translated (not showing default language text)
   - Navigation menu items are translated
   - Button labels are translated (e.g., "Sign up" → "Registrarse")
   - Footer content is translated
4. **Watch for**:
   - Untranslated strings (English text mixed with translated text)
   - Translation keys visible as text (e.g., `home.hero.title` instead of actual text)
   - Placeholder text not translated (form input placeholders)
5. Use `evaluate_javascript` to check for common translation issues:
   ```javascript
   // Check for visible translation keys (common pattern: dot-separated or bracket notation)
   JSON.stringify(Array.from(document.querySelectorAll('*')).filter(el =>
     el.children.length === 0 &&
     el.textContent?.match(/^[a-z]+\.[a-z]+(\.[a-z]+)+$/i)
   ).map(el => ({
     tag: el.tagName,
     text: el.textContent?.trim().substring(0, 80)
   })).slice(0, 10))
   ```

### Step 4: Test Form Labels and Validation in Non-Default Locale

For each page with forms, in a non-default locale:

1. Navigate to the form page with the locale prefix (e.g., `/es/login`)
2. Screenshot
3. **Assert**:
   - Form field labels are translated
   - Placeholder text is translated
   - Submit button text is translated
4. Submit the form empty to trigger validation:
   - Click submit without filling fields
   - Screenshot validation messages
   - **Assert**: Validation error messages are in the correct locale
5. Submit with invalid data (wrong email format, etc.):
   - **Assert**: Error messages are in the correct locale (not falling back to default language)

### Step 5: Test Error Pages in Non-Default Locale

1. Navigate to a non-existent route with locale prefix: `/{locale}/this-page-does-not-exist`
2. Screenshot
3. **Assert**: 404 page content is in the correct locale

### Step 6: Test Legal/Static Pages in Non-Default Locale

If legal pages exist (privacy policy, terms, etc.):

1. Navigate to each legal page with non-default locale prefix
2. Screenshot
3. **Assert**: Legal content is translated (or at minimum, the page loads without errors)
4. Check that legal page headings are in the correct language

### Step 7: Test Direct URL Navigation with Locale

1. Navigate directly to `{base_url}/{locale}/` for each locale
2. **Assert**: Page loads in the correct language
3. Navigate to `{base_url}/{locale}/login` for each locale
4. **Assert**: Login page loads in the correct language
5. Navigate to `{base_url}/` (no locale prefix)
6. **Assert**: Either redirects to default locale or serves content in default language

### Step 8: Test Locale Persistence

1. Switch to a non-default locale
2. Navigate to a different page (click a link)
3. **Assert**: The new page maintains the selected locale (URL still has locale prefix)
4. Navigate to the home page
5. **Assert**: Home page still shows the selected locale

### Step 9: Record Results

```json
{
  "flow": "i18n",
  "method": "chrome_extension",
  "locales_detected": ["en", "es"],
  "default_locale": "en",
  "steps_total": "<count>",
  "steps_passed": "<count>",
  "steps_failed": "<count>",
  "i18n_findings": [
    {
      "id": "I18N-001",
      "severity": "medium",
      "title": "Untranslated validation messages on /es/signup",
      "page": "/es/signup",
      "locale": "es",
      "description": "Form validation error messages remain in English when page is in Spanish"
    }
  ],
  "errors": [],
  "screenshots": [],
  "console_errors": []
}
```

### Severity Classification for i18n

| Severity | Examples |
|----------|---------|
| High | Language switching broken (no effect or crashes), translation keys visible as text |
| Medium | Untranslated content on key pages, validation messages in wrong language, locale not persisted |
| Low | Minor untranslated strings in secondary pages, missing flag icons, date/number format issues |

## Error Handling

- If language switching mechanism cannot be found, try direct URL navigation with locale prefixes
- If a locale is detected in routes but has no content, note it as a finding (broken locale)
- Continue testing all detected locales even if one fails
- If RTL locale is detected (ar, he, fa), check for `dir="rtl"` on `<html>` and visual layout mirroring
