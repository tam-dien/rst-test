.. file-id: 30358
.. generated: 2025-11-06T03:45:06.511176Z

Directive Stress Suite
======================

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Nulla quis sem at nibh elementum imperdiet.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: yaml

    key: value
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_67.png
    :align: center
    :width: 120px

    Caption with *emphasis*.
.. image:: /images/example_2.png
    :alt: diagram
    :align: left
    :width: 120px
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. admonition:: Important

    Fusce nec tellus sed augue semper porta.
.. admonition:: FYI

    Nulla quis sem at nibh elementum imperdiet.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 7

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 4

.. image:: /images/example_3.png
    :alt: diagram
    :align: right
    :width: 240px
.. image:: /images/example_2.png
    :alt: diagram
    :align: right
    :width: 75%
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Nulla quis sem at nibh elementum imperdiet.
Fusce nec tellus sed augue semper porta.
.. image:: /images/example_8.png
    :alt: diagram
    :align: center
    :width: 50%

.. separator: 9

.. figure:: /images/fig_42.png
    :align: left
    :width: 480px

    Demo figure.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 9

.. code-block:: python

    print('hello')
.. code-block:: yaml

    key: value
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: python
print('no indent under code-block')

.. separator: 8

.. note::

    Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: python
print('no indent under code-block')

.. separator: 9

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_69.png
    :align: right
    :width: 75%

    Test only.
.. admonition:: Heads up

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.
.. code-block:: python
print('no indent under code-block')
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 10

.. image:: /images/example_5.png
    :alt: figure
    :align: right
    :width: 50%
.. code-block:: python
print('no indent under code-block')
.. code-block:: rust

    fn main() { println!("hello"); }
.. note::

    Nulla quis sem at nibh elementum imperdiet.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: FYI

    Fusce nec tellus sed augue semper porta.
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 1

.. image:: /images/example_5.png
    :alt: figure
    :align: center
    :width: 480px
.. admonition:: Warning

    Nulla quis sem at nibh elementum imperdiet.
.. admonition:: Heads up

    Curabitur sodales ligula in libero.
.. image:: /images/example_3.png
    :alt: diagram
    :align: right
    :width: 240px
