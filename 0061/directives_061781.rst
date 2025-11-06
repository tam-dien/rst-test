.. file-id: 61781
.. generated: 2025-11-06T03:45:12.681532Z

Directive Stress Suite
======================

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 9

.. code-block:: json

    { "k": "v" }

.. separator: 9

.. figure:: /images/fig_42.png
    :align: left
    :width: 120px

    Caption with :code:`inline`.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Duis sagittis ipsum. Praesent mauris.
.. image:: /images/example_8.png
    :alt: example
    :align: left
    :width: 50%
.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 6

.. code-block:: rust

    fn main() { println!("hello"); }
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: Note

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 10

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: toml

    a = 1
b = 2

.. separator: 6

.. image:: /images/example_2.png
    :alt: diagram
    :align: left
    :width: 120px
.. code-block:: json

    { "k": "v" }

.. separator: 7

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Warning

    Fusce nec tellus sed augue semper porta.
Fusce nec tellus sed augue semper porta.
.. figure:: /images/fig_50.png
    :align: center
    :width: 75%

    Demo figure.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 3

.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_9.png
    :alt: icon
    :align: left
    :width: 120px

.. separator: 8

.. code-block:: python
print('no indent under code-block')
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 9

.. image:: /images/example_4.png
    :alt: figure
    :align: left
    :width: 50%
.. code-block:: text

    console.log("hello")

.. separator: 8

.. image:: /images/example_7.png
    :alt: icon
    :align: right
    :width: 50%
.. code-block:: rust

    fn main() { println!("hello"); }
.. admonition:: FYI

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/example_8.png
    :alt: icon
    :align: center
    :width: 50%

.. separator: 4

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: /images/fig_19.png
    :align: center
    :width: 75%

    Demo figure.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 9

.. admonition:: Heads up

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 1

.. code-block:: json

    { "k": "v" }
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_2.png
    :alt: example
    :align: right
    :width: 50%

