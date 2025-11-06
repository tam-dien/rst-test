.. file-id: 64188
.. generated: 2025-11-06T03:45:13.317690Z

Directive Stress Suite
======================

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 8

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_99.png
    :align: right
    :width: 75%

    Performance case.
.. code-block:: json

    { "k": "v" }
.. image:: /images/example_2.png
    :alt: diagram
    :align: right
    :width: 120px
.. note::

    Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: python
print('no indent under code-block')
.. admonition:: Warning

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::

    Curabitur sodales ligula in libero.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 6

.. code-block:: bash

    echo hello
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Important

    Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Note

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/example_5.png
    :alt: figure
    :align: left
    :width: 75%
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
.. note::

    Curabitur sodales ligula in libero.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/example_8.png
    :alt: figure
    :align: left
    :width: 240px
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: yaml

    key: value
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: yaml

    key: value
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: yaml

    key: value
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_3.png
    :alt: icon
    :align: center
    :width: 75%
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: toml

    a = 1
b = 2

.. separator: 4

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: Important

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_2.png
    :alt: figure
    :align: left
    :width: 50%
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_2.png
    :alt: example
    :align: left
    :width: 50%

.. separator: 10

.. code-block:: python

    print('hello')
.. note::

    Nulla quis sem at nibh elementum imperdiet.

.. separator: 2

.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 4

.. image:: /images/example_2.png
    :alt: figure
    :align: center
    :width: 120px
.. admonition:: FYI

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: FYI

    Fusce nec tellus sed augue semper porta.
Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: rust

    fn main() { println!("hello"); }
