.. file-id: 50610
.. generated: 2025-11-06T03:45:10.228564Z

Directive Stress Suite
======================

.. figure:: /images/fig_47.png
    :align: left
    :width: 480px

    Sample caption.
.. image:: /images/example_3.png
    :alt: figure
    :align: right
    :width: 50%

.. separator: 5

.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 4

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: toml

    a = 1
b = 2
.. code-block:: text

    console.log("hello")
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.

.. separator: 4

.. admonition:: Heads up

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_29.png
    :align: center
    :width: 50%

    Demo figure.
.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 3

.. code-block:: yaml

    key: value

.. separator: 1

.. image:: /images/example_8.png
    :alt: icon
    :align: left
    :width: 120px
.. code-block:: yaml

    key: value
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: python
print('no indent under code-block')
.. code-block:: python
print('no indent under code-block')
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/fig_25.png
    :align: right
    :width: 480px

    Caption with :code:`inline`.
.. code-block:: python

    print('hello')
.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 10

.. image:: /images/example_4.png
    :alt: icon
    :align: left
    :width: 75%
.. code-block:: python
print('no indent under code-block')
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 9

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_7.png
    :alt: diagram
    :align: left
    :width: 75%
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 7

.. code-block:: python
print('no indent under code-block')
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 3

.. image:: /images/example_7.png
    :alt: diagram
    :align: left
    :width: 75%
.. code-block:: text

    console.log("hello")

.. separator: 9

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 1

.. image:: /images/example_6.png
    :alt: figure
    :align: left
    :width: 75%
.. image:: /images/example_5.png
    :alt: icon
    :align: right
    :width: 75%
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Fusce nec tellus sed augue semper porta.
Duis sagittis ipsum. Praesent mauris.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 2

.. admonition:: FYI

    Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
