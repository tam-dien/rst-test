.. file-id: 16261
.. generated: 2025-11-06T03:45:03.901815Z

Directive Stress Suite
======================

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Fusce nec tellus sed augue semper porta.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.

.. separator: 3

.. code-block:: python
print('no indent under code-block')
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: Warning

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 3

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_2.png
    :alt: icon
    :align: right
    :width: 75%
.. code-block:: python
print('no indent under code-block')

.. separator: 7

.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/fig_43.png
    :align: left
    :width: 120px

    Sample caption.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 7

.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_2.png
    :alt: icon
    :align: right
    :width: 240px
.. image:: /images/example_2.png
    :alt: diagram
    :align: center
    :width: 480px

.. separator: 8

.. code-block:: yaml

    key: value
.. admonition:: Note

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/example_9.png
    :alt: icon
    :align: left
    :width: 240px

.. separator: 6

.. image:: /images/example_8.png
    :alt: icon
    :align: right
    :width: 240px
.. code-block:: python
print('no indent under code-block')
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.

.. separator: 3

.. code-block:: rust

    fn main() { println!("hello"); }
.. figure:: /images/fig_14.png
    :align: center
    :width: 50%

    Test only.

.. separator: 9

.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_6.png
    :alt: example
    :align: left
    :width: 240px
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/fig_33.png
    :align: center
    :width: 480px

    Caption with *emphasis*.
.. code-block:: json

    { "k": "v" }
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 5

.. code-block:: yaml

    key: value
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_23.png
    :align: left
    :width: 120px

    Caption with *emphasis*.

.. separator: 6

.. admonition:: Note

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 9

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 1

.. image:: /images/example_5.png
    :alt: figure
