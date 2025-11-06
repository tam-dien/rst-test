.. file-id: 58154
.. generated: 2025-11-06T03:45:11.692304Z

Directive Stress Suite
======================

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 1

.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 1

.. figure:: /images/fig_60.png
    :align: right
    :width: 480px

    Performance case.
.. image:: /images/example_2.png
    :alt: figure
    :align: right
    :width: 75%

.. separator: 1

.. image:: /images/example_5.png
    :alt: figure
    :align: left
    :width: 240px

.. separator: 5

.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_30.png
    :align: right
    :width: 75%

    Test only.
.. figure:: /images/fig_30.png
    :align: left
    :width: 120px

    Performance case.
.. image:: /images/example_2.png
    :alt: example
    :align: left
    :width: 75%

.. separator: 7

.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: python

    print('hello')

.. separator: 10

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 10

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 6

.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 8

.. note::

    Duis sagittis ipsum. Praesent mauris.
.. admonition:: Heads up

    Nulla quis sem at nibh elementum imperdiet.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/example_8.png
    :alt: example
    :align: center
    :width: 75%

.. separator: 1

.. code-block:: rust

    fn main() { println!("hello"); }
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 10

.. figure:: /images/fig_52.png
    :align: center
    :width: 240px

    Performance case.
.. image:: /images/example_4.png
    :alt: example
    :align: center
    :width: 240px
.. image:: /images/example_5.png
    :alt: icon
    :align: right
    :width: 50%

.. separator: 3

.. figure:: /images/fig_20.png
    :align: right
    :width: 240px

    Caption with :code:`inline`.
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 1

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Heads up

    Curabitur sodales ligula in libero.
.. figure:: /images/fig_49.png
    :align: left
    :width: 480px

    Test only.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 6

.. figure:: /images/fig_17.png
    :align: right
    :width: 240px

    Performance case.
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
