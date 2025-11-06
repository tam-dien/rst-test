.. file-id: 24385
.. generated: 2025-11-06T03:45:05.376418Z

Directive Stress Suite
======================

.. admonition:: Warning

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: bash

    echo hello
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: rust

    fn main() { println!("hello"); }
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Note

    Duis sagittis ipsum. Praesent mauris.
Nulla quis sem at nibh elementum imperdiet.
Nulla quis sem at nibh elementum imperdiet.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 8

.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Note

    Fusce nec tellus sed augue semper porta.

.. separator: 9

.. figure:: /images/fig_51.png
    :align: right
    :width: 480px

    Demo figure.
.. note::

    Curabitur sodales ligula in libero.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: json

    { "k": "v" }
.. figure:: /images/fig_61.png
    :align: center
    :width: 75%

    Sample caption.
.. admonition:: Warning

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 7

.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: python
print('no indent under code-block')
.. code-block:: toml

    a = 1
b = 2

.. separator: 9

.. code-block:: python

    print('hello')
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::

    Curabitur sodales ligula in libero.
.. image:: /images/example_2.png
    :alt: example
    :align: center
    :width: 75%
.. image:: /images/example_9.png
    :alt: figure
    :align: left
    :width: 75%
.. admonition:: Note

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. admonition:: Warning

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_9.png
    :alt: example
    :align: left
    :width: 120px
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python
print('no indent under code-block')

.. separator: 1

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_96.png
    :align: right
    :width: 120px

    Test only.
.. image:: /images/example_4.png
    :alt: icon
    :align: left
    :width: 120px
.. admonition:: Important

    Nulla quis sem at nibh elementum imperdiet.
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_95.png
    :align: center
    :width: 120px

    Caption with :code:`inline`.

.. separator: 7

.. image:: /images/example_8.png
    :alt: diagram
    :align: right
    :width: 120px
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
