
## Search Filters & Examples

| Filter                             | Description                                                        | Basic Example            | Concrete Example                                                                               |
| :--------------------------------- | :----------------------------------------------------------------- | :----------------------- | :--------------------------------------------------------------------------------------------- |
| **allintext**                      | Searches for occurrences of all the keywords given.                | `allintext:"keyword"`    | `allintext:"computer science syllabus"` – finds pages where all terms appear in the page body. |
| **intext**                         | Searches for occurrences of keywords all at once or one at a time. | `intext:"keyword"`       | `intext:"resume" "software engineer"` – helps locate resumes mentioning a role.                |
| **inurl**                          | Searches for a URL matching one of the keywords.                   | `inurl:"keyword"`        | `inurl:"login"` – identifies URLs related to authentication pages.                             |
| **allinurl**                       | Searches for a URL matching all the keywords in the query.         | `allinurl:"keyword"`     | `allinurl:"admin" "portal"` – narrows results to administrative portals.                       |
| **intitle**                        | Searches for occurrences of keywords in the page title.            | `intitle:"keyword"`      | `intitle:"index of"` – commonly reveals directory listing pages.                               |
| **allintitle**                     | Searches for occurrences of keywords all at a time.                | `allintitle:"keyword"`   | `allintitle:"computer science" "lecture notes"` – locates academic resources.                  |
| **site**                           | Searches only within a specific website or domain.                 | `site:"www.google.com"`  | `site:edu "computer science"` – limits results to educational institutions.                    |
| **filetype**                       | Searches for a particular filetype mentioned in the query.         | `filetype:"pdf"`         | `filetype:pdf "data structures"` – finds PDFs related to a topic.                              |
| **link**                           | Searches for external links to pages.                              | `link:"keyword"`         | `link:github.com` – finds pages that link to GitHub.                                           |
| **numrange**                       | Used to locate specific numbers in your searches.                  | `numrange:321-325`       | `"CS" numrange:100-499` – useful for course numbers or versions.                               |
| **before / after**                 | Used to search within a particular date range.                     | `before:YYYY-MM-DD`      | `filetype:pdf "computer science" before:2015-01-01` – finds older documents.                   |
| **allinanchor / inanchor**         | Shows sites which have the keyterms in links pointing to them.     | `inanchor:keyword`       | `inanchor:"research paper"` – reveals frequently referenced pages.                             |
| **allinpostauthor / inpostauthor** | Finds blog posts written by specific individuals.                  | `allinpostauthor:"name"` | `allinpostauthor:"john smith"` – locates posts by a given author.                              |
| **related**                        | Lists web pages similar to a specified web page.                   | `related:site`           | `related:mit.edu` – finds similar academic institutions.                                       |
| **cache**                          | Shows the version of the web page that Google has in its cache.    | `cache:site`             | `cache:example.com` – displays Google’s cached copy of a page.                                 |

---

### `intext`

Searches for one or more keywords in the page text.

```
intext:"resume" "software engineer"
```

Useful for identifying resumes or professional documents.

---

### `inurl`

Searches for URLs containing a keyword.

```
inurl:"login"
```

Helps identify pages related to authentication or access portals.

---

### `allinurl`

Searches for URLs containing **all specified keywords**.

```
allinurl:"admin" "portal"
```

Narrows results to more specific URL patterns.

---

### `intitle`

Searches for keywords in the page title.

```
intitle:"index of"
```

Often used to identify directory listing pages.

---

### `allintitle`

Searches for titles containing all keywords.

```
allintitle:"computer science" "lecture notes"
```

Useful for academic or educational content discovery.

---

### `site`

Limits results to a specific domain.

```
site:edu "computer science"
```

Restricts searches to educational institutions.

---

### `filetype`

Searches for specific file formats.

```
filetype:pdf "data structures"
```

Used to find documents such as PDFs or reports.

---

### `link`

Finds pages that link to a specified site.

```
link:github.com
```

Identifies external references to a domain.

---

### `numrange`

Searches for numbers within a defined range.

```
"CS" numrange:100-499
```

Helpful for locating course numbers or document versions.

---

### `before / after`

Filters results by publication date.

```
filetype:pdf "computer science" before:2015-01-01
```

Useful for discovering older or archived content.

---

### `allinanchor / inanchor`

Searches anchor (link) text pointing to pages.

```
inanchor:"research paper"
```

Reveals pages frequently linked using specific keywords.

---

### `allinpostauthor / inpostauthor`

Searches for blog posts written by a specific author.

```
allinpostauthor:"john smith"
```

Used to identify content attributed to an individual.

---

### `related`

Finds websites similar to a given site.

```
related:mit.edu
```

Helps identify organizations or institutions with similar content.

---

### `cache`

Displays Google’s cached version of a webpage.

```
cache:example.com
```

Shows previously indexed versions of pages.

---

## Advanced Combined Examples

The real power of Google Dorking comes from **combining multiple filters** to create highly targeted searches.

### Example 1: Find public PDFs from universities

```
site:edu filetype:pdf "computer science"
```

Finds publicly available computer science PDFs hosted by educational institutions.

### Example 2: Locate resumes mentioning a company

```
filetype:pdf "resume" "software engineer"
```

Useful for understanding how individuals describe skills and roles publicly.

### Example 3: Identify older academic material

```
site:edu filetype:pdf "data structures" before:2010-01-01
```

Shows how historical documents may still be accessible online.

### Example 4: Discover exposed directories with context

```
intitle:"index of" "lecture notes"
```

Helps identify open directories containing course materials.

### Example 5: Find organization-specific email patterns

```
site:example.com "@example.com" filetype:pdf
```

Demonstrates how a single exposed document can reveal email formats.

### Example 6: Research similar organizations

```
related:stanford.edu "computer science"
```

Finds institutions with similar academic focus.

---
