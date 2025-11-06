.. file-id: 56928
.. generated: 2025-11-06T03:45:11.382341Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_13.png
    :align: right
    :width: 120px

    Caption with *emphasis*.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 2

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_87.png
    :align: right
    :width: 240px

    Performance case.
.. code-block:: rust

    fn main() { println!("hello"); }
.. note::

    Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.

.. separator: 7

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_55.png
    :align: right
    :width: 480px

    Test only.
.. figure:: /images/fig_99.png
    :align: center
    :width: 480px

    Caption with :code:`inline`.
.. image:: /images/example_5.png
    :alt: diagram
    :align: center
    :width: 480px
.. admonition:: FYI

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 8

.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_3.png
    :alt: diagram
    :align: right
    :width: 120px
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_39.png
    :align: center
    :width: 480px

    Caption with *emphasis*.
.. code-block:: python
print('no indent under code-block')
.. code-block:: yaml

    key: value
.. image:: /images/example_3.png
    :alt: example
    :align: right
    :width: 50%
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.
.. note::

    Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 4

.. figure:: /images/fig_38.png
    :align: center
    :width: 50%

    Demo figure.
.. figure:: /images/fig_25.png
    :align: right
    :width: 240px

    Test only.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 5

.. image:: /images/example_6.png
    :alt: example
    :align: left
    :width: 240px
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_82.png
    :align: left
    :width: 120px

    Demo figure.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Note

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.
.. image:: /images/example_6.png
    :alt: figure
    :align: center
    :width: 50%
.. image:: /images/example_1.png
    :alt: icon
    :align: left
    :width: 240px
.. code-block:: rust

    fn main() { println!("hello"); }
.. admonition:: Warning

    Curabitur sodales ligula in libero.
.. figure:: /images/fig_13.png
    :align: left
    :width: 120px

    Caption with *emphasis*.
.. admonition:: Important

    Nulla quis sem at nibh elementum imperdiet.
Curabitur sodales ligula in libero.
