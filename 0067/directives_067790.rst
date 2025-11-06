.. file-id: 67790
.. generated: 2025-11-06T03:45:14.101660Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2

.. separator: 10

.. code-block:: toml

    a = 1
b = 2
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')
.. code-block:: yaml

    key: value
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 4

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_74.png
    :align: left
    :width: 240px

    Test only.
.. code-block:: python
print('no indent under code-block')

.. separator: 2

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_47.png
    :align: center
    :width: 120px

    Caption with *emphasis*.
.. image:: /images/example_6.png
    :alt: figure
    :align: left
    :width: 480px
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 8

.. image:: /images/example_1.png
    :alt: diagram
    :align: right
    :width: 240px
.. code-block:: rust

    fn main() { println!("hello"); }
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 2

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_32.png
    :align: center
    :width: 75%

    Demo figure.
.. figure:: /images/fig_32.png
    :align: center
    :width: 480px

    Demo figure.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_12.png
    :align: left
    :width: 480px

    Demo figure.

.. separator: 8

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_4.png
    :alt: figure
    :align: left
    :width: 480px
.. image:: /images/example_9.png
    :alt: icon
    :align: right
    :width: 240px
.. code-block:: python
print('no indent under code-block')
.. admonition:: Note

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Nulla quis sem at nibh elementum imperdiet.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 1

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_6.png
    :alt: diagram
    :align: center
    :width: 480px
.. note::

    Curabitur sodales ligula in libero.
Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Duis sagittis ipsum. Praesent mauris.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_63.png
    :align: left
    :width: 75%

    Performance case.

.. separator: 6

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_71.png
    :align: left
    :width: 75%
