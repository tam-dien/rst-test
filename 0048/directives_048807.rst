.. file-id: 48807
.. generated: 2025-11-06T03:45:09.912450Z

Directive Stress Suite
======================

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: yaml

    key: value
.. code-block:: bash

    echo hello

.. separator: 9

.. code-block:: python
print('no indent under code-block')
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python
print('no indent under code-block')
.. code-block:: python
print('no indent under code-block')
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: text

    console.log("hello")

.. separator: 4

.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: json

    { "k": "v" }

.. separator: 4

.. figure:: /images/fig_67.png
    :align: center
    :width: 50%

    Demo figure.
.. figure:: /images/fig_88.png
    :align: right
    :width: 480px

    Caption with :code:`inline`.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')

.. separator: 4

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: rust

    fn main() { println!("hello"); }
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
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 10

.. image:: /images/example_8.png
    :alt: diagram
    :align: right
    :width: 50%

.. separator: 1

.. code-block:: json

    { "k": "v" }
.. code-block:: text

    console.log("hello")
.. admonition:: FYI

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: rust

    fn main() { println!("hello"); }
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: toml

    a = 1
b = 2
.. code-block:: json

    { "k": "v" }
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_5.png
    :alt: icon
    :align: right
    :width: 50%

.. separator: 5

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 8

.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: bash

    echo hello
.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. admonition:: Heads up

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.

.. separator: 3

.. image:: /images/example_6.png
    :alt: diagram
    :align: left
    :width: 50%
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/example_6.png
    :alt: diagram
    :align: right
    :width: 240px
.. note::

    Curabitur sodales ligula in libero.

.. separator: 7

.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample
