.. file-id: 19273
.. generated: 2025-11-06T03:45:04.491233Z

Directive Stress Suite
======================

.. image:: /images/example_2.png
    :alt: diagram
    :align: center
    :width: 50%

.. separator: 1

.. image:: /images/example_1.png
    :alt: icon
    :align: right
    :width: 75%
.. code-block:: json

    { "k": "v" }
.. admonition:: FYI

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Note

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/example_9.png
    :alt: icon
    :align: left
    :width: 50%
.. image:: /images/example_8.png
    :alt: example
    :align: left
    :width: 120px

.. separator: 1

.. figure:: /images/fig_24.png
    :align: left
    :width: 50%

    Performance case.
.. code-block:: yaml

    key: value
.. admonition:: FYI

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::

    Curabitur sodales ligula in libero.

.. separator: 2

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 2

.. code-block:: rust

    fn main() { println!("hello"); }
.. admonition:: FYI

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/fig_18.png
    :align: right
    :width: 50%

    Performance case.

.. separator: 3

.. image:: /images/example_4.png
    :alt: example
    :align: center
    :width: 480px
.. image:: /images/example_4.png
    :alt: diagram
    :align: right
    :width: 240px
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 1

.. code-block:: text

    console.log("hello")
.. code-block:: python

    print('hello')

.. separator: 10

.. note::

    Nulla quis sem at nibh elementum imperdiet.

.. separator: 2

.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: yaml

    key: value
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 7

.. code-block:: toml

    a = 1
b = 2
.. image:: /images/example_6.png
    :alt: icon
    :align: center
    :width: 240px
.. figure:: /images/fig_10.png
    :align: left
    :width: 480px

    Caption with :code:`inline`.
.. code-block:: python
print('no indent under code-block')

.. separator: 2

.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.
