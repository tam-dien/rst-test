.. file-id: 37
.. generated: 2025-11-06T03:45:01.038027Z

Directive Stress Suite
======================

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.
.. figure:: /images/fig_24.png
    :align: left
    :width: 75%

    Caption with *emphasis*.
.. code-block:: text

    console.log("hello")
.. image:: /images/example_2.png
    :alt: diagram
    :align: right
    :width: 50%
.. note::

    Duis sagittis ipsum. Praesent mauris.
Nulla quis sem at nibh elementum imperdiet.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 4

.. code-block:: python
print('no indent under code-block')
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python

    print('hello')
.. image:: /images/example_2.png
    :alt: diagram
    :align: left
    :width: 120px
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 9

.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: text

    console.log("hello")
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 6

.. code-block:: bash

    echo hello
.. code-block:: text

    console.log("hello")
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.

.. separator: 4

.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 8

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: Warning

    Curabitur sodales ligula in libero.
.. admonition:: FYI

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. admonition:: FYI

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/example_6.png
    :alt: diagram
    :align: left
    :width: 75%

.. separator: 3

.. figure:: /images/fig_94.png
    :align: right
    :width: 480px

    Caption with *emphasis*.

.. separator: 10

.. code-block:: python
print('no indent under code-block')
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 1

.. admonition:: FYI

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: rust

    fn main() { println!("hello"); }
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_4.png
    :alt: figure
    :align: left
    :width: 75%
.. admonition:: Warning

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/fig_84.png
    :align: left
    :width: 480px

    Caption with :code:`inline`.
.. code-block:: bash

    echo hello
.. figure:: /images/fig_17.png
    :align: right
    :width: 75%

    Sample caption.
.. figure:: /images/fig_56.png
    :align: center
    :width: 120px

    Test only.
.. image:: /images/example_1.png
    :alt: figure
    :align: right
    :width: 240px
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: python
