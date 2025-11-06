.. file-id: 57014
.. generated: 2025-11-06T03:45:11.397411Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: yaml

    key: value
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_8.png
    :alt: figure
    :align: left
    :width: 240px

.. separator: 9

.. image:: /images/example_8.png
    :alt: figure
    :align: right
    :width: 120px
.. figure:: /images/fig_49.png
    :align: right
    :width: 480px

    Sample caption.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 5

.. code-block:: json

    { "k": "v" }
.. code-block:: text

    console.log("hello")
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: rust

    fn main() { println!("hello"); }
.. image:: /images/example_6.png
    :alt: icon
    :align: right
    :width: 50%

.. separator: 6

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_63.png
    :align: right
    :width: 480px

    Demo figure.

.. separator: 2

.. figure:: /images/fig_96.png
    :align: right
    :width: 120px

    Sample caption.
.. code-block:: python

    print('hello')
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 8

.. image:: /images/example_1.png
    :alt: figure
    :align: left
    :width: 240px
.. image:: /images/example_3.png
    :alt: figure
    :align: center
    :width: 240px
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 9

.. image:: /images/example_1.png
    :alt: figure
    :align: center
    :width: 75%
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/example_3.png
    :alt: icon
    :align: right
    :width: 480px
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Curabitur sodales ligula in libero.
Fusce nec tellus sed augue semper porta.
.. image:: /images/example_5.png
    :alt: icon
    :align: right
    :width: 240px
.. image:: /images/example_9.png
    :alt: example
    :align: right
    :width: 50%
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: /images/fig_48.png
    :align: left
    :width: 75%

    Caption with :code:`inline`.

.. separator: 1

.. figure:: /images/fig_33.png
    :align: left
    :width: 240px

    Demo figure.

.. separator: 10

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Note

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. admonition:: Heads up

    Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::

    Duis sagittis ipsum. Praesent mauris.
Nulla quis sem at nibh elementum imperdiet.
Nulla quis sem at nibh elementum imperdiet.
.. admonition:: python
    :unknown-opt: foo
