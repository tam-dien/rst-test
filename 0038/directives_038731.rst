.. file-id: 38731
.. generated: 2025-11-06T03:45:08.048427Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2

.. separator: 7

.. code-block:: python
print('no indent under code-block')
.. admonition:: Warning

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: Warning

    Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/fig_30.png
    :align: right
    :width: 240px

    Demo figure.
.. note::

    Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 8

.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_90.png
    :align: center
    :width: 480px

    Demo figure.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 1

.. admonition:: Warning

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Fusce nec tellus sed augue semper porta.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_76.png
    :align: right
    :width: 75%

    Performance case.
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: toml

    a = 1
b = 2
.. image:: /images/example_7.png
    :alt: figure
    :align: right
    :width: 120px
.. code-block:: python

    print('hello')
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 6

.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: /images/example_6.png
    :alt: diagram
    :align: right
    :width: 480px
.. figure:: /images/fig_15.png
    :align: center
    :width: 480px

    Demo figure.

.. separator: 10

.. figure:: /images/fig_26.png
    :align: center
    :width: 120px

    Test only.

.. separator: 9

.. image:: /images/example_9.png
    :alt: figure
    :align: center
    :width: 75%

.. separator: 3

.. code-block:: python

    print('hello')
.. image:: /images/example_3.png
    :alt: example
    :align: center
    :width: 50%
.. figure:: /images/fig_41.png
    :align: center
    :width: 120px

    Demo figure.

.. separator: 7

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_35.png
    :align: center
    :width: 50%

    Caption with :code:`inline`.
.. image:: /images/example_7.png
    :alt: example
    :align: right
    :width: 120px

.. separator: 2

.. note::

    Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 1

.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: rust

    fn main() { println!("hello"); }
.. figure:: /images/fig_71.png
    :align: left
    :width: 50%

    Sample caption.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
