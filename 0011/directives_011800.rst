.. file-id: 11800
.. generated: 2025-11-06T03:45:03.110650Z

Directive Stress Suite
======================

.. image:: /images/example_4.png
    :alt: icon
    :align: left
    :width: 50%
.. image:: /images/example_5.png
    :alt: diagram
    :align: right
    :width: 480px
.. code-block:: python
print('no indent under code-block')

.. separator: 6

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/fig_53.png
    :align: center
    :width: 480px

    Demo figure.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: rust

    fn main() { println!("hello"); }
.. admonition:: Important

    Fusce nec tellus sed augue semper porta.
.. image:: /images/example_9.png
    :alt: example
    :align: center
    :width: 50%
.. code-block:: toml

    a = 1
b = 2
.. code-block:: bash

    echo hello

.. separator: 10

.. image:: /images/example_8.png
    :alt: diagram
    :align: right
    :width: 75%
.. code-block:: json

    { "k": "v" }
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: python

    print('hello')
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: toml

    a = 1
b = 2
.. image:: /images/example_2.png
    :alt: figure
    :align: center
    :width: 240px
.. figure:: /images/fig_45.png
    :align: center
    :width: 50%

    Performance case.
.. figure:: /images/fig_50.png
    :align: right
    :width: 50%

    Caption with :code:`inline`.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 8

.. figure:: /images/fig_99.png
    :align: right
    :width: 75%

    Sample caption.
.. image:: /images/example_4.png
    :alt: example
    :align: right
    :width: 75%
.. code-block:: python
print('no indent under code-block')

.. separator: 3

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Warning

    Nulla quis sem at nibh elementum imperdiet.
Fusce nec tellus sed augue semper porta.
.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 7

.. image:: /images/example_5.png
    :alt: figure
    :align: right
    :width: 240px

.. separator: 10

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: json

    { "k": "v" }

.. separator: 3

.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 9

.. note::

    Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_3.png
    :alt: figure
    :align: left
    :width: 50%
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 2

.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample
