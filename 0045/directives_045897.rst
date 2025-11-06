.. file-id: 45897
.. generated: 2025-11-06T03:45:09.369975Z

Directive Stress Suite
======================

.. image:: /images/example_4.png
    :alt: figure
    :align: center
    :width: 240px
.. code-block:: toml

    a = 1
b = 2

.. separator: 9

.. code-block:: python

    print('hello')
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')
.. code-block:: json

    { "k": "v" }

.. separator: 1

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Fusce nec tellus sed augue semper porta.
Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 2

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.
Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_7.png
    :alt: diagram
    :align: left
    :width: 50%
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_63.png
    :align: right
    :width: 240px

    Demo figure.
.. note::

    Fusce nec tellus sed augue semper porta.

.. separator: 4

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: json

    { "k": "v" }
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 9

.. code-block:: python
print('no indent under code-block')

.. separator: 6

.. note::

    Duis sagittis ipsum. Praesent mauris.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 7

.. code-block:: python
print('no indent under code-block')
.. code-block:: python

    print('hello')

.. separator: 1

.. image:: /images/example_6.png
    :alt: example
    :align: left
    :width: 50%
.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: yaml

    key: value
.. note::

    Fusce nec tellus sed augue semper porta.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/fig_54.png
    :align: right
    :width: 480px

    Performance case.
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 4

.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 5

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: text

