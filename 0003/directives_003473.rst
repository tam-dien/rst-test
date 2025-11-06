.. file-id: 3473
.. generated: 2025-11-06T03:45:01.610121Z

Directive Stress Suite
======================

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_2.png
    :alt: diagram
    :align: right
    :width: 75%
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_66.png
    :align: left
    :width: 240px

    Sample caption.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_59.png
    :align: left
    :width: 120px

    Demo figure.
.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Fusce nec tellus sed augue semper porta.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_13.png
    :align: right
    :width: 75%

    Sample caption.

.. separator: 3

.. code-block:: rust

    fn main() { println!("hello"); }
.. admonition:: Note

    Duis sagittis ipsum. Praesent mauris.
.. image:: /images/example_4.png
    :alt: figure
    :align: right
    :width: 480px
.. code-block:: text

    console.log("hello")
.. admonition:: Warning

    Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/fig_29.png
    :align: right
    :width: 480px

    Sample caption.
.. figure:: /images/fig_43.png
    :align: center
    :width: 480px

    Caption with :code:`inline`.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: json

    { "k": "v" }
.. image:: /images/example_4.png
    :alt: icon
    :align: center
    :width: 120px
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: text

    console.log("hello")
.. figure:: /images/fig_73.png
    :align: right
    :width: 50%

    Sample caption.

.. separator: 6

.. code-block:: python
print('no indent under code-block')
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python
print('no indent under code-block')

.. separator: 7

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 5

.. admonition:: FYI

    Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: bash

    echo hello
.. figure:: /images/fig_57.png
    :align: left
    :width: 240px

    Caption with *emphasis*.
.. figure:: /images/fig_10.png
    :align: right
    :width: 480px

    Caption with :code:`inline`.
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_2.png
    :alt: diagram
    :align: center
    :width: 240px

.. separator: 4

.. admonition:: FYI

    Duis sagittis ipsum. Praesent mauris.

.. separator: 1

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_7.png
    :alt: icon
    :align: right
    :width: 240px
.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/fig_30.png
    :align: left
    :width: 120px

    Sample caption.
.. code-block:: toml

    a = 1
b = 2
.. image:: /images/y.png
    :width: 120px
    :width: 240px
