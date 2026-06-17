.. _httpx_transport:

HTTPXTransport
==============

The HTTPXTransport is a sync transport using the `httpx2`_ library
and allows you to send GraphQL queries using the HTTP protocol.

.. note::

    The `httpx2`_ library requires Python 3.10 or higher.

Reference: :class:`gql.transport.httpx.HTTPXTransport`

.. literalinclude:: ../code_examples/httpx_sync.py

.. _httpx2: https://httpx2.pydantic.dev
