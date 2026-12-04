[![Slippers](https://mitchel.me/slippers/img/slippers.svg)](https://github.com/mixxorz/slippers)

---

[![PyPI version](https://badge.fury.io/py/slippers.svg)](https://badge.fury.io/py/slippers)
[![PyPI Supported Python Versions](https://img.shields.io/pypi/pyversions/slippers.svg)](https://pypi.python.org/pypi/slippers/)
[![PyPI Supported Django Versions](https://img.shields.io/pypi/djversions/slippers.svg)](https://docs.djangoproject.com/en/dev/releases/)
[![GitHub Actions (Code quality and tests)](https://github.com/mixxorz/slippers/workflows/Code%20quality%20and%20tests/badge.svg)](https://github.com/mixxorz/slippers)

Build reusable components in Django without writing a single line of Python.

```django
{% #Quote %}
  {% QuotePhoto src=”/project-hail-mary.jpg” %}

  {% #QuoteText %}
    “I penetrated the outer cell membrane with a nanosyringe.”
    “You poked it with a stick?”
    “No!” I said. “Well. Yes. But it was a scientific poke
    with a very scientific stick.”
  {% /QuoteText %}

  {% #QuoteAttribution %}
    Andy Weir, Project Hail Mary
  {% /QuoteAttribution %}
{% /Quote %}
```

## What is Slippers?

The Django Template Language is awesome. It's fast, rich in features, and overall pretty great to work with.

Slippers aims to augment DTL, adding just enough functionality to make building interfaces just that bit more _comfortable_.

It includes additional template tags and filters, but its headline feature is **reusable components**.

```django
{% #Button variant="primary" %}See how it works{% /Button %}
```

[See how it works](https://mitchel.me/slippers/getting-started/)

## Installation

Slippers requires Python 3.11 or later and Django 5.2 or later. Use a pairing supported by
[Django](https://docs.djangoproject.com/en/stable/faq/install/#what-python-version-can-i-use-with-django).

```
pip install slippers
```

Add it to your `INSTALLED_APPS`:

```python
INSTALLED_APPS = [
    ...
    'slippers',
    ...
]
```

## Documentation

Full documentation can be found on the [Slippers documentation site](https://mitchel.me/slippers/).

## Contributors

[![Contributors](https://contrib.rocks/image?repo=mixxorz/slippers)](https://github.com/mixxorz/slippers/graphs/contributors)

## License

MIT
