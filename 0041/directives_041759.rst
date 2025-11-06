.. file-id: 41759
.. generated: 2025-11-06T03:45:08.612116Z

Directive Stress Suite
======================

.. code-block:: python
print('no indent under code-block')

.. separator: 10

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: json

    { "k": "v" }
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_74.png
    :align: left
    :width: 480px

    Demo figure.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Warning

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: python
print('no indent under code-block')
.. code-block:: rust

    fn main() { println!("hello"); }
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 5

.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_22.png
    :align: center
    :width: 75%

    Performance case.

.. separator: 4

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: text

    console.log("hello")

.. separator: 10

.. figure:: /images/fig_70.png
    :align: right
    :width: 240px

    Performance case.
.. code-block:: toml

    a = 1
b = 2

.. separator: 4

.. note::

    Fusce nec tellus sed augue semper porta.
Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/fig_39.png
    :align: center
    :width: 75%

    Performance case.
.. note::

    Duis sagittis ipsum. Praesent mauris.
.. code-block:: toml

    a = 1
b = 2
.. image:: /images/example_4.png
    :alt: figure
    :align: left
    :width: 240px
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 1

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: bash

    echo hello
.. image:: /images/example_1.png
    :alt: figure
    :align: left
    :width: 50%
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python
print('no indent under code-block')
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::

    Curabitur sodales ligula in libero.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python

    print('hello')
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 1

.. note::

    Curabitur sodales ligula in libero.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_8.png
    :alt: diagram
    :align: left
    :width: 240px
