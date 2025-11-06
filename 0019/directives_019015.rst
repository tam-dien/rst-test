.. file-id: 19015
.. generated: 2025-11-06T03:45:04.448744Z

Directive Stress Suite
======================

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Warning

    Duis sagittis ipsum. Praesent mauris.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Heads up

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.
.. image:: /images/example_1.png
    :alt: diagram
    :align: center
    :width: 120px
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_43.png
    :align: left
    :width: 240px

    Demo figure.

.. separator: 2

.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 8

.. image:: /images/example_7.png
    :alt: figure
    :align: right
    :width: 75%

.. separator: 6

.. image:: /images/example_4.png
    :alt: example
    :align: left
    :width: 75%
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_8.png
    :alt: example
    :align: left
    :width: 75%
.. code-block:: bash

    echo hello
.. admonition:: FYI

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/example_2.png
    :alt: diagram
    :align: right
    :width: 75%
.. code-block:: python

    print('hello')

.. separator: 4

.. note::

    Curabitur sodales ligula in libero.

.. separator: 3

.. figure:: /images/fig_41.png
    :align: right
    :width: 50%

    Demo figure.
.. note::

    Duis sagittis ipsum. Praesent mauris.

.. separator: 8

.. note::

    Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: python

    print('hello')

.. separator: 2

.. code-block:: json

    { "k": "v" }
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Nulla quis sem at nibh elementum imperdiet.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/fig_74.png
    :align: left
    :width: 480px

    Demo figure.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Heads up

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 9

.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: toml

    a = 1
b = 2
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 3

.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: text

    console.log("hello")

.. separator: 10

.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: /images/x.png
    :width: 200px
