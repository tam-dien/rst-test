.. file-id: 38384
.. generated: 2025-11-06T03:45:07.989915Z

Directive Stress Suite
======================

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Curabitur sodales ligula in libero.
Curabitur sodales ligula in libero.
.. code-block:: bash

    echo hello
.. note::

    Duis sagittis ipsum. Praesent mauris.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 3

.. code-block:: python
print('no indent under code-block')
.. code-block:: python
print('no indent under code-block')

.. separator: 3

.. code-block:: rust

    fn main() { println!("hello"); }
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 1

.. code-block:: python
print('no indent under code-block')

.. separator: 6

.. code-block:: toml

    a = 1
b = 2

.. separator: 6

.. code-block:: python
print('no indent under code-block')

.. separator: 7

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Heads up

    Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.
.. image:: /images/example_5.png
    :alt: diagram
    :align: right
    :width: 480px
.. note::

    Curabitur sodales ligula in libero.
.. figure:: /images/fig_46.png
    :align: left
    :width: 75%

    Sample caption.
.. admonition:: Warning

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: text

    console.log("hello")
.. figure:: /images/fig_34.png
    :align: center
    :width: 480px

    Caption with *emphasis*.
.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 8

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 5

.. image:: /images/example_9.png
    :alt: icon
    :align: center
    :width: 480px
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 2

.. image:: /images/example_3.png
    :alt: figure
    :align: right
    :width: 240px
.. admonition:: Heads up

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Heads up

    Nulla quis sem at nibh elementum imperdiet.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/fig_19.png
    :align: right
    :width: 240px

    Demo figure.
.. admonition:: Note

    Fusce nec tellus sed augue semper porta.
Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.
.. code-block:: python
print('no indent under code-block')

.. separator: 1

.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/example_5.png
    :alt: diagram
    :align: right
    :width: 75%
.. code-block:: python
print('no indent under code-block')
.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: python
print('no indent under code-block')
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_20.png
    :align: right
    :width: 480px

    Caption with :code:`inline`.
.. admonition:: Important

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 3

.. note::

    Nulla quis sem at nibh elementum imperdiet.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 7

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
