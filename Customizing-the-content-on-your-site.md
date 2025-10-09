# Introduction
By default Academic Pages provides five different types of content that are used to generate pages:
- **Blog Posts** - found in `_posts`, these are structed as Markdown files (`*.md`) and support tagging by category `tags` by default.
- **Portfolio** - found in `_portfolio`, these can either be Markdown files (`*.md`) and parsed as such, or HTML files (`*.html`) where everything below the heading with be parsed as HTML. These support grouping by `collection` by default.
- **Publications** - found in `_publications`, these are intended to list publications (e.g., manuscripts, books, etc.) along citation information, abstracts, and downloads if desired. 
- **Talks** - found in `_talks`, these are intended to list talks given in reverse chronological order (i.e., newest to oldest).
- **Teaching** - found in `_teaching`, these are intended to list classes talked in reverse chronological order (i.e., newest to oldest).

**Remember** that Academic pages is built using Jekyll and follows [Jekyll's conventions for sorting pages](https://jekyllrb.com/docs/structure/), which is based upon the assumption that Markdown files are named using the format `YEAR-MONTH-DAY-title.MARKUP`. As such, chronological sorting is typically derived from the filename itself.

## Collections and Categories
Within Academic Pages the majority of user content is classified as either a collection or a category. *Collections* include entries that make up the Portfolio, Publications, Talks, and Teaching and each has a different rendering pathway that allows for customization of the relevant aggregate page. Whereas *category* is intended to offer an additional level of filtering for blog posts and similar entries. Much of this distinction is limited to the programming of the template and rendering of websites that make use of the Academic Pages template. 

# Publications

## Publication Categories
In order versions of the Academic Pages template, all publications are rendered in reverse chronological order (i.e., newest to oldest) with no regard to the publication venue (e.g., book, journal, conference papers, etc.). However, as the template approaches the v0.9 release, support for publications categories was added. By default the following categories are included in the `_config.yml`

```yaml
publication_category:
  books:
    title: 'Books'
  manuscripts:
    title: 'Journal Articles'    
  conferences:
    title: 'Conference Papers'
```

Where primary entry is the publication category (ex., `manuscripts`) and the `title` is what will be rendered on the [Publications page](https://academicpages.github.io/publications/). The specific category can then be supplied in the header of the publication (ex., `category: manuscripts`) as [shown in the examples](https://github.com/academicpages/academicpages.github.io/tree/master/_publications). If you do not wish to use publication categories, simply comment out or remove the `publication_category` section from the `_config.yml` file.

Additional categories can be added by appending them to the list under `publication_category`; for example, to add "Preprints" as a publication category, `publication_category` would need to be updated as follows:

```yaml
publication_category:
  books:
    title: 'Books'
  manuscripts:
    title: 'Journal Articles'    
  conferences:
    title: 'Conference Papers'
  preprints:
    title: 'Preprints'
```

Note that the *key* field (ex., `books`, `manuscripts`, ect.) is case sensitive and it is recommended that it be limited to lowercase character with underscores if possible. The `value` field may contain any printable characters as long as they are enclosed by either single or double quotes. if quotes are needed as part of the title, can can be escaped by using either a backslash:

```yaml
message: "This string contains a \"double quote\" and a backslash \\."
```

or by double quoting:

```yaml
message: 'This string contains a single ''quote''.'
```

## Order of Publications
The default order of publications is controlled by code similar to the following in `_pages/publications.md` or `_pages/publications.html` (depending on the version of the template you are using):

```liquid
{% for post in site.publications reversed %}
  {% include archive-single.html %}
{% endfor %}
```

The `reversed` keyword results in the entries being listed in reverse chronological order (i.e., newest to oldest), removing the keyword will result in chronological order (i.e., oldest to newest).

# Order of Portfolio
The default order of publications is controlled by the following in `_pages/portfolio.html`

```liquid
{% for post in site.portfolio %}
  {% include archive-single.html %}
{% endfor %}
```

In this case, the lack of the `reversed` keyword after `site.portfolio` indicates that the entries will be listed in chronological order (i.e., oldest to newest), adding the keyword as in the following example will result in reverse chronological order (i.e., newest to oldest):

```liquid
{% for post in site.portfolio reversed %}
  {% include archive-single.html %}
{% endfor %}
```
