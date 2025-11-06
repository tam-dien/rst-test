.. file-id: 36475
.. generated: 2025-11-06T03:45:07.656107Z

Directive Stress Suite
======================

.. figure:: /images/fig_90.png
    :align: center
    :width: 50%

    Caption with :code:`inline`.

.. separator: 1

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_49.png
    :align: right
    :width: 50%

    Sample caption.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_5.png
    :alt: diagram
    :align: center
    :width: 120px

.. separator: 10

.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 8

.. code-block:: toml

    a = 1
b = 2
.. code-block:: yaml

    key: value

.. separator: 8

.. figure:: /images/fig_57.png
    :align: right
    :width: 75%

    Sample caption.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 6

.. code-block:: text

    console.log("hello")
.. note::

    Duis sagittis ipsum. Praesent mauris.

.. separator: 3

.. code-block:: yaml

    key: value
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: FYI

    Nulla quis sem at nibh elementum imperdiet.
Nulla quis sem at nibh elementum imperdiet.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: /images/fig_36.png
    :align: left
    :width: 120px

    Caption with :code:`inline`.
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: FYI

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 6

.. note::

    Duis sagittis ipsum. Praesent mauris.
.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: rust

    fn main() { println!("hello"); }
.. admonition:: Warning

    Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 1

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: python
print('no indent under code-block')
.. admonition:: Warning

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/example_3.png
    :alt: figure
    :align: right
    :width: 50%

.. separator: 7

.. code-block:: toml

    a = 1
b = 2
.. code-block:: python

    print('hello')

.. separator: 4

.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 5

.. code-block:: python
print('no indent under code-block')

.. separator: 9

.. figure:: /images/fig_61.png
    :align: right
    :width: 480px

    Caption with :code:`inline`.
.. image:: /images/example_7.png
    :alt: diagram
    :align: center
    :width: 75%
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 7

.. code-block:: python
print('no indent under code-block')
.. note::

    Duis sagittis ipsum. Praesent mauris.
.. image:: /images/example_4.png
    :alt: example
    :align: center
    :width: 50%
.. figure:: /images/fig_47.png
    :align: right
    :width: 75%

    Caption with :code:`inline`.
.. code-block:: yaml

    key: value
.. code-block:: toml

    a = 1
b = 2
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: /images/x.png
    :unknown-opt: foo
