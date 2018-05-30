I don't care about supporting python 2, so this will be a one-way conversion without the use of any compatibility libs like future or six.

The first step is: ``2to3-3.6 -w *.py */*.py */*/*.py`` which seems to be mostly print statements

Here's the stuff that 2to3 didn't handle or handled using assumptions that don't work for this particular code:

# Simple package or module changes

* ``StringIO.StringIO`` -> ``io.BytesIO`` _probably; most of my use of StringIO was for raw bytes, not strings of text_
* ``cStringIO.StringIO`` -> ``io.BytesIO`` as above
* ``__next__`` -> ``next`` which 2to3 doesn't seem to catch all the time?

# urllib2

```
-import urllib2 as urllib2
+import urllib.request
+import urllib.error

         try:
-            request = urllib2.Request(self.url)
-            response = urllib2.urlopen(request)
+            request = urllib.request.Request(self.url)
+            response = urllib.request.urlopen(request)
             self.data = response.read()
-        except urllib2.URLError, e:
+        except urllib.error.URLError as e:
             self.error = e
```

# TypeError: 'float' object cannot be interpreted as an integer

Stuff doesn't seem to be automatically cast to an integer in some spaces, like the ``range`` command. Have to use the new ``\\`` operator where an int result is expected. (Or convert to an int explicitly, I suppose)

# lists to iterators

There are a lot of places where stuff in python2 returns a list but in python3 returns an iterator. 2to3 seems to err on the side of caution and replace code like this:

```
-                    for k,v in pairs.iteritems():
+                    for k,v in list(pairs.items()):
```
when in this case it really doesn't need to be and could be left as ``for k,x in pairs.items()``. Fortunately, this is easy to search for: ``in list`` will identify the set of replacements to consider.

# ord

The uses of ord were typically to get a numeric equivalent of a text character, and in py3 Omnivore mostly operates on bytes. Most of the uses of ord can be simply removed.

# traceback.format_exc

In py3, format_exc doesn't take an exception as the argument; it looks at the global variable sys.last_traceback

