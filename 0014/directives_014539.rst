.. file-id: 14539
.. generated: 2025-11-06T03:45:03.586891Z

Directive Stress Suite
======================

.. code-block:: python
print('no indent under code-block')
.. admonition:: Warning

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: toml

    a = 1
b = 2
.. code-block:: yaml

    key: value
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. admonition:: Important

    Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 2

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Important

    Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 3

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python
print('no indent under code-block')
.. admonition:: Note

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 8

.. image:: /images/example_6.png
    :alt: example
    :align: center
    :width: 50%
.. image:: /images/example_7.png
    :alt: example
    :align: left
    :width: 75%

.. separator: 3

.. figure:: /images/fig_89.png
    :align: right
    :width: 240px

    Performance case.
.. admonition:: Note

    Nulla quis sem at nibh elementum imperdiet.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: python
print('no indent under code-block')
.. code-block:: python
print('no indent under code-block')
.. admonition:: Note

    Nulla quis sem at nibh elementum imperdiet.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/fig_48.png
    :align: right
    :width: 75%

    Sample caption.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 1

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_8.png
    :alt: diagram
    :align: left
    :width: 120px
.. admonition:: Warning

    Nulla quis sem at nibh elementum imperdiet.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_1.png
    :alt: icon
    :align: center
    :width: 75%

.. separator: 6

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_9.png
    :alt: diagram
    :align: center
    :width: 50%
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_56.png
    :align: left
    :width: 120px

    Demo figure.

.. separator: 1

.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_75.png
    :align: right
    :width: 240px

    Test only.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: Note

    Fusce nec tellus sed augue semper porta.
Fusce nec tellus sed augue semper porta.
.. admonition:: Note

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/example_5.png
    :alt: diagram
    :align: left
    :width: 240px
