.. file-id: 20599
.. generated: 2025-11-06T03:45:04.736351Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 3

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_54.png
    :align: center
    :width: 120px

    Demo figure.
.. code-block:: yaml

    key: value
.. image:: /images/example_1.png
    :alt: icon
    :align: left
    :width: 75%
.. figure:: /images/fig_95.png
    :align: right
    :width: 480px

    Performance case.
.. code-block:: json

    { "k": "v" }

.. separator: 9

.. code-block:: python
print('no indent under code-block')
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: python
print('no indent under code-block')
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_65.png
    :align: center
    :width: 480px

    Sample caption.

.. separator: 6

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_6.png
    :alt: example
    :align: left
    :width: 75%
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 6

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.
.. image:: /images/example_3.png
    :alt: figure
    :align: right
    :width: 75%
.. image:: /images/example_3.png
    :alt: diagram
    :align: left
    :width: 50%

.. separator: 6

.. code-block:: python

    print('hello')

.. separator: 6

.. code-block:: text

    console.log("hello")
.. figure:: /images/fig_58.png
    :align: center
    :width: 50%

    Caption with :code:`inline`.
.. code-block:: text

    console.log("hello")

.. separator: 8

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')
.. code-block:: rust

    fn main() { println!("hello"); }
.. admonition:: FYI

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: bash

    echo hello
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 10

.. code-block:: text

    console.log("hello")
.. figure:: /images/fig_13.png
    :align: center
    :width: 75%

    Test only.
.. note::

    Curabitur sodales ligula in libero.
Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: toml

    a = 1
b = 2
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 5

.. figure:: /images/fig_93.png
    :align: center
    :width: 120px

    Sample caption.
.. code-block:: python
