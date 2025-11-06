.. file-id: 11786
.. generated: 2025-11-06T03:45:03.108363Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2

.. separator: 3

.. code-block:: text

    console.log("hello")

.. separator: 1

.. note::

    Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. admonition:: FYI

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/example_5.png
    :alt: icon
    :align: center
    :width: 75%

.. separator: 4

.. code-block:: toml

    a = 1
b = 2

.. separator: 8

.. image:: /images/example_9.png
    :alt: example
    :align: right
    :width: 240px
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: FYI

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: toml

    a = 1
b = 2
.. code-block:: python

    print('hello')
.. note::

    Fusce nec tellus sed augue semper porta.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_48.png
    :align: right
    :width: 75%

    Caption with :code:`inline`.
.. figure:: /images/fig_77.png
    :align: left
    :width: 240px

    Caption with :code:`inline`.
.. code-block:: bash

    echo hello

.. separator: 5

.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/fig_68.png
    :align: left
    :width: 480px

    Sample caption.
.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 4

.. code-block:: rust

    fn main() { println!("hello"); }
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_5.png
    :alt: example
    :align: center
    :width: 480px
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Curabitur sodales ligula in libero.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 4

.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_5.png
    :alt: diagram
    :align: left
    :width: 480px
.. admonition:: Warning

    Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 5

.. code-block:: json

    { "k": "v" }
.. code-block:: python
print('no indent under code-block')
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 5

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: python
print('no indent under code-block')
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Nulla quis sem at nibh elementum imperdiet.
.. admonition:: Heads up

    Fusce nec tellus sed augue semper porta.
.. image:: /images/example_9.png
    :alt: example
    :align: right
    :width: 75%
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_5.png
    :alt: figure
    :align: right
    :width: 480px
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Curabitur sodales ligula in libero.
.. code-block:: bash

