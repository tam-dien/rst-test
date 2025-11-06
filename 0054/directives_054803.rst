.. file-id: 54803
.. generated: 2025-11-06T03:45:10.955810Z

Directive Stress Suite
======================

.. image:: /images/example_2.png
    :alt: icon
    :align: left
    :width: 50%

.. separator: 9

.. code-block:: json

    { "k": "v" }

.. separator: 1

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_5.png
    :alt: figure
    :align: center
    :width: 480px
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_9.png
    :alt: figure
    :align: right
    :width: 120px
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_57.png
    :align: right
    :width: 240px

    Demo figure.
.. figure:: /images/fig_11.png
    :align: right
    :width: 75%

    Sample caption.
.. image:: /images/example_2.png
    :alt: icon
    :align: left
    :width: 480px
.. code-block:: python

    print('hello')

.. separator: 8

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_15.png
    :align: center
    :width: 480px

    Demo figure.
.. image:: /images/example_5.png
    :alt: diagram
    :align: right
    :width: 50%
.. code-block:: python
print('no indent under code-block')
.. code-block:: bash

    echo hello

.. separator: 3

.. admonition:: FYI

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: bash

    echo hello
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_5.png
    :alt: example
    :align: center
    :width: 120px
.. admonition:: Warning

    Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: json

    { "k": "v" }
.. code-block:: rust

    fn main() { println!("hello"); }
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 10

.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_48.png
    :align: left
    :width: 50%

    Caption with :code:`inline`.

.. separator: 8

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Fusce nec tellus sed augue semper porta.

.. separator: 1

.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_52.png
    :align: center
    :width: 480px

    Performance case.
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Curabitur sodales ligula in libero.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 10

.. image:: /images/example_9.png
    :alt: icon
    :align: right
    :width: 240px
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

