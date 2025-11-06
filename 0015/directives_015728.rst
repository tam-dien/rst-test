.. file-id: 15728
.. generated: 2025-11-06T03:45:03.808719Z

Directive Stress Suite
======================

.. code-block:: json

    { "k": "v" }

.. separator: 2

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')

.. separator: 1

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: python

    print('hello')
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.
.. image:: /images/example_8.png
    :alt: figure
    :align: right
    :width: 50%
.. image:: /images/example_8.png
    :alt: figure
    :align: center
    :width: 75%
.. figure:: /images/fig_42.png
    :align: center
    :width: 240px

    Caption with *emphasis*.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.
.. image:: /images/example_1.png
    :alt: diagram
    :align: left
    :width: 75%

.. separator: 4

.. code-block:: bash

    echo hello
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: text

    console.log("hello")
.. figure:: /images/fig_42.png
    :align: right
    :width: 50%

    Test only.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 1

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_59.png
    :align: right
    :width: 240px

    Caption with *emphasis*.
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_2.png
    :alt: diagram
    :align: center
    :width: 50%
.. figure:: /images/fig_55.png
    :align: center
    :width: 120px

    Sample caption.

.. separator: 5

.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_7.png
    :alt: example
    :align: left
    :width: 480px
.. figure:: /images/fig_69.png
    :align: center
    :width: 120px

    Sample caption.
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_91.png
    :align: left
    :width: 50%

    Sample caption.
.. figure:: /images/fig_15.png
    :align: left
    :width: 240px

    Sample caption.

.. separator: 5

.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Duis sagittis ipsum. Praesent mauris.
Nulla quis sem at nibh elementum imperdiet.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/example_4.png
    :alt: figure
    :align: right
    :width: 240px
.. code-block:: toml

    a = 1
b = 2
.. code-block:: rust

    fn main() { println!("hello"); }
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 8

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Important

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. ???::
    option1: value
   bad_indent_option: oops
