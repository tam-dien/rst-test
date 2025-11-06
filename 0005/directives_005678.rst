.. file-id: 5678
.. generated: 2025-11-06T03:45:01.989349Z

Directive Stress Suite
======================

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Curabitur sodales ligula in libero.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/example_5.png
    :alt: example
    :align: center
    :width: 75%
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: toml

    a = 1
b = 2

.. separator: 5

.. code-block:: rust

    fn main() { println!("hello"); }
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_36.png
    :align: left
    :width: 75%

    Demo figure.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_17.png
    :align: left
    :width: 50%

    Caption with :code:`inline`.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 4

.. image:: /images/example_4.png
    :alt: diagram
    :align: right
    :width: 120px
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 8

.. image:: /images/example_4.png
    :alt: icon
    :align: right
    :width: 75%

.. separator: 7

.. image:: /images/example_3.png
    :alt: diagram
    :align: center
    :width: 120px
.. admonition:: Warning

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 1

.. admonition:: Warning

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. admonition:: FYI

    Nulla quis sem at nibh elementum imperdiet.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_7.png
    :alt: icon
    :align: left
    :width: 50%
.. image:: /images/example_9.png
    :alt: icon
    :align: right
    :width: 480px
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 5

.. code-block:: python
print('no indent under code-block')

.. separator: 4

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::

    Nulla quis sem at nibh elementum imperdiet.
.. code-block:: json

    { "k": "v" }
.. code-block:: python

    print('hello')
.. code-block:: yaml

    key: value
.. figure:: /images/fig_18.png
    :align: center
    :width: 240px

    Caption with *emphasis*.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: toml

    a = 1
b = 2
.. admonition:: Note

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/example_8.png
    :alt: diagram
    :align: left
    :width: 240px
.. code-block:: json

    { "k": "v" }
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample
