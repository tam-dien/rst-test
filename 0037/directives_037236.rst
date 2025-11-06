.. file-id: 37236
.. generated: 2025-11-06T03:45:07.781185Z

Directive Stress Suite
======================

.. code-block:: text

    console.log("hello")

.. separator: 6

.. figure:: /images/fig_17.png
    :align: center
    :width: 50%

    Sample caption.
.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/fig_45.png
    :align: center
    :width: 120px

    Caption with :code:`inline`.

.. separator: 2

.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Nulla quis sem at nibh elementum imperdiet.
Fusce nec tellus sed augue semper porta.
.. figure:: /images/fig_14.png
    :align: left
    :width: 240px

    Demo figure.

.. separator: 1

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_8.png
    :alt: icon
    :align: right
    :width: 240px
.. image:: /images/example_5.png
    :alt: example
    :align: right
    :width: 120px
.. code-block:: python

    print('hello')
.. code-block:: yaml

    key: value

.. separator: 4

.. figure:: /images/fig_29.png
    :align: right
    :width: 120px

    Sample caption.
.. image:: /images/example_5.png
    :alt: figure
    :align: left
    :width: 75%

.. separator: 2

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/example_7.png
    :alt: figure
    :align: right
    :width: 480px

.. separator: 3

.. code-block:: rust

    fn main() { println!("hello"); }
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_2.png
    :alt: example
    :align: left
    :width: 480px
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_67.png
    :align: left
    :width: 75%

    Caption with *emphasis*.

.. separator: 8

.. image:: /images/example_6.png
    :alt: icon
    :align: center
    :width: 240px
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: python

    print('hello')
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 9

.. code-block:: python
print('no indent under code-block')

.. separator: 6

.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 1

.. admonition:: Important

    Fusce nec tellus sed augue semper porta.
Fusce nec tellus sed augue semper porta.

.. separator: 7

.. figure:: /images/fig_85.png
    :align: right
    :width: 240px

    Test only.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 2

.. code-block:: bash

    echo hello
.. code-block:: python
print('no indent under code-block')
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 2

.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: json

    { "k": "v" }
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample
