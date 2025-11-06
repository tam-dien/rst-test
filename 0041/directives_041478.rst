.. file-id: 41478
.. generated: 2025-11-06T03:45:08.561102Z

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

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 1

.. code-block:: python
print('no indent under code-block')
.. note::

    Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 1

.. image:: /images/example_4.png
    :alt: example
    :align: left
    :width: 50%
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 2

.. admonition:: Important

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')

.. separator: 4

.. code-block:: python

    print('hello')

.. separator: 1

.. figure:: /images/fig_23.png
    :align: left
    :width: 240px

    Sample caption.
.. admonition:: Important

    Fusce nec tellus sed augue semper porta.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 9

.. code-block:: text

    console.log("hello")
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_5.png
    :alt: example
    :align: right
    :width: 480px
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: text

    console.log("hello")

.. separator: 4

.. code-block:: toml

    a = 1
b = 2

.. separator: 6

.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 6

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_9.png
    :alt: example
    :align: right
    :width: 480px
.. image:: /images/example_5.png
    :alt: figure
    :align: left
    :width: 120px
.. image:: /images/example_8.png
    :alt: example
    :align: right
    :width: 480px

.. separator: 3

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 4

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::

    Duis sagittis ipsum. Praesent mauris.
.. image:: /images/example_6.png
    :alt: example
    :align: center
    :width: 75%
.. figure:: /images/fig_41.png
    :align: right
    :width: 480px

    Sample caption.
.. figure:: /images/fig_45.png
