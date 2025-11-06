.. file-id: 3744
.. generated: 2025-11-06T03:45:01.654870Z

Directive Stress Suite
======================

.. note::

    Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. admonition:: Note

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: toml

    a = 1
b = 2
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 4

.. image:: /images/example_2.png
    :alt: icon
    :align: left
    :width: 240px
.. code-block:: toml

    a = 1
b = 2
.. code-block:: python
print('no indent under code-block')
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_66.png
    :align: left
    :width: 75%

    Sample caption.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_71.png
    :align: right
    :width: 480px

    Caption with :code:`inline`.
.. figure:: /images/fig_13.png
    :align: right
    :width: 480px

    Performance case.

.. separator: 2

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 8

.. note::

    Nulla quis sem at nibh elementum imperdiet.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python

    print('hello')
.. code-block:: python
print('no indent under code-block')
.. admonition:: Note

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: FYI

    Nulla quis sem at nibh elementum imperdiet.
Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.

.. separator: 4

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Curabitur sodales ligula in libero.
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 1

.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/fig_60.png
    :align: left
    :width: 480px

    Performance case.
.. code-block:: bash

    echo hello
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_6.png
    :alt: figure
    :align: right
    :width: 75%
.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 1

.. figure:: /images/fig_65.png
    :align: right
    :width: 120px

    Sample caption.

.. separator: 9

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: Heads up

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 5

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 7

.. admonition:: Important

    Curabitur sodales ligula in libero.
Fusce nec tellus sed augue semper porta.
.. image:: /images/example_5.png
    :alt: icon
    :align: left
    :width: 75%
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
