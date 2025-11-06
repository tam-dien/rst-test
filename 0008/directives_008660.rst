.. file-id: 8660
.. generated: 2025-11-06T03:45:02.518721Z

Directive Stress Suite
======================

.. code-block:: text

    console.log("hello")

.. separator: 8

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_5.png
    :alt: figure
    :align: center
    :width: 480px
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. admonition:: Note

    Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::

    Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_87.png
    :align: right
    :width: 75%

    Caption with *emphasis*.
.. admonition:: Heads up

    Fusce nec tellus sed augue semper porta.
.. figure:: /images/fig_80.png
    :align: left
    :width: 50%

    Caption with *emphasis*.

.. separator: 1

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 3

.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_83.png
    :align: right
    :width: 120px

    Test only.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_30.png
    :align: center
    :width: 240px

    Caption with :code:`inline`.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 3

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 1

.. admonition:: Note

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 6

.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.
Nulla quis sem at nibh elementum imperdiet.
.. admonition:: Heads up

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Nulla quis sem at nibh elementum imperdiet.
.. admonition:: Important

    Curabitur sodales ligula in libero.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')

.. separator: 3

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_6.png
    :alt: icon
    :align: center
    :width: 240px
.. note::

    Duis sagittis ipsum. Praesent mauris.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_5.png
    :alt: icon
    :align: center
    :width: 120px
.. image:: /images/example_3.png
    :alt: example
    :align: left
    :width: 75%
.. code-block:: rust

    fn main() { println!("hello"); }
.. image:: /images/example_8.png
    :alt: figure
    :align: center
    :width: 480px
.. image:: /images/example_1.png
    :alt: diagram
    :align: left
    :width: 120px
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 6

.. image:: /images/example_2.png
    :alt: figure
    :align: right
    :width: 120px
.. code-block:: toml

    a = 1
b = 2
