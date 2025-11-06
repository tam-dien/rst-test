.. file-id: 33845
.. generated: 2025-11-06T03:45:07.220144Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2

.. separator: 4

.. figure:: /images/fig_46.png
    :align: right
    :width: 75%

    Demo figure.

.. separator: 8

.. code-block:: python
print('no indent under code-block')
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 5

.. code-block:: python
print('no indent under code-block')

.. separator: 4

.. figure:: /images/fig_63.png
    :align: left
    :width: 120px

    Caption with :code:`inline`.

.. separator: 10

.. code-block:: rust

    fn main() { println!("hello"); }
.. figure:: /images/fig_22.png
    :align: center
    :width: 50%

    Performance case.
.. image:: /images/example_5.png
    :alt: diagram
    :align: center
    :width: 75%
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 10

.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_2.png
    :alt: figure
    :align: left
    :width: 240px
.. code-block:: python
print('no indent under code-block')
.. admonition:: Note

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/example_5.png
    :alt: diagram
    :align: right
    :width: 50%

.. separator: 6

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: bash

    echo hello
.. code-block:: toml

    a = 1
b = 2
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Note

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Nulla quis sem at nibh elementum imperdiet.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/fig_89.png
    :align: left
    :width: 50%

    Caption with :code:`inline`.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/fig_66.png
    :align: left
    :width: 50%

    Performance case.
.. code-block:: python
print('no indent under code-block')
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: bash

    echo hello
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: FYI

    Fusce nec tellus sed augue semper porta.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Nulla quis sem at nibh elementum imperdiet.
.. code-block:: bash

    echo hello
.. code-block:: json

    { "k": "v" }
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Heads up

    Fusce nec tellus sed augue semper porta.
.. image:: /images/example_8.png
    :alt: example
    :align: center
    :width: 480px
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_6.png
    :alt: icon
    :align: left
    :width: 120px
.. figure:: /images/fig_39.png
    :align: left
    :width: 50%

    Test only.
.. code-block:: python
print('no indent under code-block')
.. code-block:: python
print('no indent under code-block')
.. note::
