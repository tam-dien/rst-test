.. file-id: 8734
.. generated: 2025-11-06T03:45:02.531562Z

Directive Stress Suite
======================

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Heads up

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/example_1.png
    :alt: figure
    :align: right
    :width: 75%
.. figure:: /images/fig_26.png
    :align: right
    :width: 120px

    Performance case.
.. figure:: /images/fig_58.png
    :align: center
    :width: 50%

    Demo figure.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. admonition:: Heads up

    Fusce nec tellus sed augue semper porta.

.. separator: 10

.. code-block:: rust

    fn main() { println!("hello"); }
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_1.png
    :alt: icon
    :align: left
    :width: 75%

.. separator: 7

.. image:: /images/example_2.png
    :alt: diagram
    :align: right
    :width: 50%
.. image:: /images/example_3.png
    :alt: diagram
    :align: right
    :width: 50%

.. separator: 4

.. figure:: /images/fig_21.png
    :align: left
    :width: 75%

    Sample caption.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. admonition:: Heads up

    Curabitur sodales ligula in libero.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::

    Fusce nec tellus sed augue semper porta.
Nulla quis sem at nibh elementum imperdiet.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/fig_79.png
    :align: right
    :width: 480px

    Demo figure.
.. note::

    Curabitur sodales ligula in libero.

.. separator: 2

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 1

.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python
print('no indent under code-block')

.. separator: 7

.. admonition:: Note

    Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.
.. note::

    Duis sagittis ipsum. Praesent mauris.
.. admonition:: Note

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.
.. admonition:: Important

    Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.
.. code-block:: python
print('no indent under code-block')
.. note::

    Fusce nec tellus sed augue semper porta.
.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: python
print('no indent under code-block')
.. admonition:: Important

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.
.. image:: /images/example_3.png
    :alt: example
    :align: left
    :width: 480px

.. separator: 8

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_24.png
    :align: left
    :width: 240px

    Demo figure.

.. separator: 8

.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Heads up

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: text

    console.log("hello")
.. admonition:: Heads up

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: text

    console.log("hello")
.. admonition:: Warning
