Creating test database for alias 'default'...
.F.E
======================================================================
ERROR: test_index (freesources.tests.FreesourcesTestCase)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/usr/src/fs_site/freesources/tests.py", line 14, in test_index
    resp = self.client.get('/freesources/')
  File "/usr/local/lib/python2.7/dist-packages/django/test/client.py", line 529, in get
    **extra)
  File "/usr/local/lib/python2.7/dist-packages/django/test/client.py", line 333, in get
    return self.generic('GET', path, secure=secure, **r)
  File "/usr/local/lib/python2.7/dist-packages/django/test/client.py", line 409, in generic
    return self.request(**r)
  File "/usr/local/lib/python2.7/dist-packages/django/test/client.py", line 494, in request
    six.reraise(*exc_info)
  File "/usr/local/lib/python2.7/dist-packages/django/core/handlers/exception.py", line 39, in inner
    response = get_response(request)
  File "/usr/local/lib/python2.7/dist-packages/django/core/handlers/base.py", line 249, in _legacy_get_response
    response = self._get_response(request)
  File "/usr/local/lib/python2.7/dist-packages/django/core/handlers/base.py", line 187, in _get_response
    response = self.process_exception_by_middleware(e, request)
  File "/usr/local/lib/python2.7/dist-packages/django/core/handlers/base.py", line 185, in _get_response
    response = wrapped_callback(request, *callback_args, **callback_kwargs)
  File "/usr/src/fs_site/freesources/views.py", line 56, in index
    ;""",[request.user.id])
  File "/usr/local/lib/python2.7/dist-packages/django/db/backends/utils.py", line 64, in execute
    return self.cursor.execute(sql, params)
  File "/usr/local/lib/python2.7/dist-packages/django/db/utils.py", line 94, in __exit__
    six.reraise(dj_exc_type, dj_exc_value, traceback)
  File "/usr/local/lib/python2.7/dist-packages/django/db/backends/utils.py", line 64, in execute
    return self.cursor.execute(sql, params)
  File "/usr/local/lib/python2.7/dist-packages/django/db/backends/mysql/base.py", line 110, in execute
    return self.cursor.execute(query, args)
  File "/usr/lib/python2.7/dist-packages/MySQLdb/cursors.py", line 226, in execute
    self.errorhandler(self, exc, value)
  File "/usr/lib/python2.7/dist-packages/MySQLdb/connections.py", line 36, in defaulterrorhandler
    raise errorvalue
ProgrammingError: (1146, "Table 'FreeSource_test.Events' doesn't exist")

======================================================================
FAIL: test_add_marker (freesources.tests.FreesourcesTestCase)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/usr/src/fs_site/freesources/tests.py", line 21, in test_add_marker
    self.assertEqual(resp.status_code, 404)
AssertionError: 302 != 404

----------------------------------------------------------------------
Ran 4 tests in 0.228s

FAILED (failures=1, errors=1)
Destroying test database for alias 'default'...