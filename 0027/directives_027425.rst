.. file-id: 27425
.. generated: 2025-11-06T03:45:05.948722Z

Directive Stress Suite
======================

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: json

    { "k": "v" }
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: text

    console.log("hello")
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: json

    { "k": "v" }
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: json

    { "k": "v" }
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 3

.. image:: /images/example_4.png
    :alt: example
    :align: right
    :width: 120px

.. separator: 8

.. admonition:: FYI

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. admonition:: Heads up

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 6

.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: toml

    a = 1
b = 2
.. image:: /images/example_5.png
    :alt: diagram
    :align: center
    :width: 75%

.. separator: 7

.. code-block:: json

    { "k": "v" }

.. separator: 9

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_67.png
    :align: center
    :width: 120px

    Caption with :code:`inline`.
.. admonition:: FYI

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_2.png
    :alt: diagram
    :align: left
    :width: 480px
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 3

.. admonition:: Heads up

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 6

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 10

.. image:: /images/example_6.png
    :alt: figure
    :align: right
    :width: 50%
.. admonition:: Note

    Fusce nec tellus sed augue semper porta.
.. figure:: /images/fig_82.png
    :align: right
    :width: 240px

    Test only.
.. code-block:: python
print('no indent under code-block')
.. note::

    Curabitur sodales ligula in libero.
.. code-block:: json

    { "k": "v" }
.. image:: /images/example_9.png
    :alt: figure
    :align: left
