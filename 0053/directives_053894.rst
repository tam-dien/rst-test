.. file-id: 53894
.. generated: 2025-11-06T03:45:10.775073Z

Directive Stress Suite
======================

.. image:: /images/example_8.png
    :alt: icon
    :align: left
    :width: 50%
.. code-block:: python
print('no indent under code-block')
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: rust

    fn main() { println!("hello"); }
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_12.png
    :align: left
    :width: 50%

    Caption with :code:`inline`.
.. code-block:: python
print('no indent under code-block')

.. separator: 7

.. code-block:: rust

    fn main() { println!("hello"); }
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: rust

    fn main() { println!("hello"); }
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 5

.. code-block:: toml

    a = 1
b = 2
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 4

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_1.png
    :alt: figure
    :align: right
    :width: 75%
.. note::

    Duis sagittis ipsum. Praesent mauris.

.. separator: 6

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')

.. separator: 6

.. figure:: /images/fig_90.png
    :align: left
    :width: 50%

    Demo figure.

.. separator: 4

.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_6.png
    :alt: diagram
    :align: right
    :width: 50%
.. figure:: /images/fig_91.png
    :align: left
    :width: 240px

    Caption with :code:`inline`.

.. separator: 9

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Fusce nec tellus sed augue semper porta.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. admonition:: Note

    Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: toml

    a = 1
b = 2
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 8

.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Note

    Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.
Curabitur sodales ligula in libero.

.. separator: 10

.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
