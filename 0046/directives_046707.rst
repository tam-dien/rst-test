.. file-id: 46707
.. generated: 2025-11-06T03:45:09.531237Z

Directive Stress Suite
======================

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_62.png
    :align: right
    :width: 120px

    Sample caption.

.. separator: 8

.. code-block:: yaml

    key: value
.. figure:: /images/fig_84.png
    :align: center
    :width: 50%

    Test only.
.. note::

    Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 5

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: python
print('no indent under code-block')

.. separator: 7

.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 2

.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Note

    Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. admonition:: FYI

    Curabitur sodales ligula in libero.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 4

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
.. image:: /images/example_4.png
    :alt: figure
    :align: left
    :width: 120px
.. code-block:: text

    console.log("hello")
.. image:: /images/example_8.png
    :alt: figure
    :align: center
    :width: 50%
.. figure:: /images/fig_47.png
    :align: center
    :width: 50%

    Caption with :code:`inline`.
.. image:: /images/example_9.png
    :alt: diagram
    :align: right
    :width: 75%
.. note::

    Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 10

.. code-block:: python
print('no indent under code-block')

.. separator: 1

.. note::

    Nulla quis sem at nibh elementum imperdiet.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 4

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_5.png
    :alt: figure
    :align: right
    :width: 240px

.. separator: 4

.. code-block:: toml

    a = 1
b = 2
.. code-block:: python
print('no indent under code-block')

.. separator: 2

.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_9.png
    :alt: icon
    :align: right
    :width: 480px
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: python
print('no indent under code-block')
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: rust

    fn main() { println!("hello"); }
.. admonition:: Warning

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
Curabitur sodales ligula in libero.

.. separator: 6

.. admonition:: Note

    Nulla quis sem at nibh elementum imperdiet.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.
.. admonition:: Heads up

    Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
.. admonition:: Warning
