.. file-id: 4649
.. generated: 2025-11-06T03:45:01.805052Z

Directive Stress Suite
======================

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Nulla quis sem at nibh elementum imperdiet.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_7.png
    :alt: icon
    :align: left
    :width: 50%
.. figure:: /images/fig_49.png
    :align: center
    :width: 75%

    Sample caption.

.. separator: 9

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: rust

    fn main() { println!("hello"); }
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')

.. separator: 10

.. admonition:: FYI

    Curabitur sodales ligula in libero.
.. figure:: /images/fig_56.png
    :align: left
    :width: 480px

    Caption with :code:`inline`.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 1

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 8

.. image:: /images/example_2.png
    :alt: icon
    :align: left
    :width: 75%
.. code-block:: rust

    fn main() { println!("hello"); }
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: python

    print('hello')

.. separator: 1

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/fig_14.png
    :align: left
    :width: 120px

    Sample caption.
.. figure:: /images/fig_47.png
    :align: center
    :width: 240px

    Demo figure.
.. figure:: /images/fig_84.png
    :align: left
    :width: 480px

    Test only.
.. code-block:: json

    { "k": "v" }

.. separator: 2

.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: /images/example_8.png
    :alt: example
    :align: left
    :width: 50%
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: toml

    a = 1
b = 2
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: python
print('no indent under code-block')
.. code-block:: toml

    a = 1
b = 2
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 7

.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Heads up

    Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/fig_54.png
    :align: right
    :width: 120px

    Caption with *emphasis*.
.. code-block:: json

    { "k": "v" }
.. code-block:: text

    console.log("hello")
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_8.png
    :alt: icon
    :align: left
    :width: 240px
.. admonition:: Warning

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/fig_85.png
    :align: left
