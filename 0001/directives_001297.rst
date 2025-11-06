.. file-id: 1297
.. generated: 2025-11-06T03:45:01.256818Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 6

.. note::

    Fusce nec tellus sed augue semper porta.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: yaml

    key: value
.. code-block:: toml

    a = 1
b = 2
.. note::

    Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.
.. image:: /images/example_1.png
    :alt: icon
    :align: right
    :width: 120px

.. separator: 7

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 7

.. note::

    Duis sagittis ipsum. Praesent mauris.

.. separator: 3

.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 8

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_63.png
    :align: right
    :width: 75%

    Demo figure.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
.. image:: /images/example_4.png
    :alt: icon
    :align: left
    :width: 50%
.. figure:: /images/fig_95.png
    :align: center
    :width: 120px

    Demo figure.
.. figure:: /images/fig_59.png
    :align: right
    :width: 240px

    Demo figure.
.. code-block:: json

    { "k": "v" }
.. code-block:: python

    print('hello')
.. image:: /images/example_7.png
    :alt: diagram
    :align: center
    :width: 75%
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.

.. separator: 4

.. code-block:: bash

    echo hello

.. separator: 3

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. admonition:: Heads up

    Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 6

.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/fig_18.png
    :align: left
    :width: 50%

    Caption with *emphasis*.

.. separator: 8

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_37.png
    :align: center
    :width: 50%

    Test only.
.. code-block:: yaml

    key: value

.. separator: 5

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python
print('no indent under code-block')

.. separator: 6

.. code-block:: text

