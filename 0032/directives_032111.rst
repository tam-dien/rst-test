.. file-id: 32111
.. generated: 2025-11-06T03:45:06.866357Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2

.. separator: 5

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 10

.. code-block:: text

    console.log("hello")
.. admonition:: Note

    Curabitur sodales ligula in libero.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/fig_93.png
    :align: left
    :width: 50%

    Caption with :code:`inline`.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 5

.. admonition:: Note

    Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_28.png
    :align: right
    :width: 50%

    Demo figure.

.. separator: 10

.. image:: /images/example_7.png
    :alt: figure
    :align: center
    :width: 120px
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 7

.. code-block:: toml

    a = 1
b = 2
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_6.png
    :alt: diagram
    :align: right
    :width: 120px

.. separator: 8

.. note::

    Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. admonition:: FYI

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: python
print('no indent under code-block')
.. admonition:: Heads up

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Nulla quis sem at nibh elementum imperdiet.
.. code-block:: python
print('no indent under code-block')

.. separator: 2

.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: text

    console.log("hello")

.. separator: 2

.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 3

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Warning

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Fusce nec tellus sed augue semper porta.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 8

.. image:: /images/example_9.png
    :alt: icon
    :align: left
    :width: 120px
.. code-block:: rust

    fn main() { println!("hello"); }
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 3

.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: bash

    echo hello
.. figure:: /images/fig_11.png
    :align: left
    :width: 480px

    Performance case.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.

