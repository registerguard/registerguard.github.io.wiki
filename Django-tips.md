**Note to RG staff:** There's also some [Django tips found in our private "Tracker" repo's WIKI](https://github.com/registerguard/tracker/wiki).

---

### How to delete template cache fragment

Navigate to your Django project.

In this example, I want to delete a cache key named "`footer`".

Fire up the Django python interpreter:

```bash
$ python manage.py shell
```

At the python prompt, run:

```py
>>> import hashlib
>>> from django.core.cache import cache
>>> from django.template import resolve_variable
>>> from django.utils.http import urlquote
>>> args = hashlib.md5(u':'.join([urlquote('')]))
>>> cache_key = 'template.cache.%s.%s' % ('footer', args.hexdigest())
>>> cache.has_key(cache_key)
True
>>> cache.delete(cache_key)
>>>
```

Done!

---

### How to delete template cache fragment ([original version](https://docs.google.com/document/d/1n8BB0Nwscydi_druvUIhfqNt68o_S9MgY_mFbWUbYVo/edit?usp=sharing))

Kill the template fragment cache:

```py
'''
See https://code.djangoproject.com/browser/django/trunk/django/templatetags/cache.py#L25
First, get the cache key … 
'''

>>> import hashlib
>>> from django.core.cache import cache
>>> from django.template import resolve_variable
>>> from django.utils.http import urlquote

'''
The hashlib argument below can be empty, i.e. ''
'''

>>> args = hashlib.md5(u':'.join([urlquote('RG Index: UO President Richard Lariviere')]))
>>> cache_key = 'template.cache.%s.%s' % ('generic_index_cache', args.hexdigest())
>>> cache.has_key(cache_key)
True
>>> cache.delete(cache_key)
```
---

### Kill a page URL cache

```py
>>> from django.core.cache import cache
>>> from django.http import HttpRequest
>>> from django.utils.cache import _generate_cache_header_key
>>> request = HttpRequest()
>>> key_prefix = ''
>>> request.path = '/topics/lariviere/'
>>> key = _generate_cache_header_key(key_prefix, request)
>>> key
'views.decorators.cache.cache_header..0fed4bf32cb4982c2b50402ea06ca664.en-us'
>>> cache.has_key(key)
True
>>> cache.set(key, None,  0)
>>> cache.has_key(key)
False
```

