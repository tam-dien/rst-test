.. file-id: 40855
.. generated: 2025-11-06T03:45:08.448108Z

Directive Stress Suite
======================

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 10

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_3.png
    :alt: example
    :align: left
    :width: 50%
.. code-block:: python
print('no indent under code-block')
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: json

    { "k": "v" }
.. figure:: /images/fig_81.png
    :align: center
    :width: 480px

    Caption with *emphasis*.

.. separator: 1

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 1

.. image:: /images/example_2.png
    :alt: example
    :align: left
    :width: 120px
.. figure:: /images/fig_83.png
    :align: left
    :width: 480px

    Caption with :code:`inline`.
.. image:: /images/example_2.png
    :alt: example
    :align: center
    :width: 120px

.. separator: 2

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_9.png
    :alt: icon
    :align: center
    :width: 480px
.. figure:: /images/fig_63.png
    :align: center
    :width: 120px

    Test only.

.. separator: 10

.. image:: /images/example_1.png
    :alt: diagram
    :align: left
    :width: 240px
.. code-block:: python

    print('hello')
.. figure:: /images/fig_56.png
    :align: center
    :width: 480px

    Test only.
.. admonition:: Heads up

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 5

.. figure:: /images/fig_15.png
    :align: right
    :width: 75%

    Test only.

.. separator: 8

.. code-block:: python
print('no indent under code-block')

.. separator: 5

.. image:: /images/example_6.png
    :alt: diagram
    :align: center
    :width: 75%
.. image:: /images/example_3.png
    :alt: icon
    :align: center
    :width: 240px
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Heads up

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: toml

    a = 1
b = 2
.. code-block:: python

    print('hello')
.. code-block:: rust

    fn main() { println!("hello"); }
.. note::

    Fusce nec tellus sed augue semper porta.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: text

    console.log("hello")

.. separator: 5

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 8

.. admonition:: FYI

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: toml

    a = 1
b = 2
.. note::

    Fusce nec tellus sed augue semper porta.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_4.png
    :alt: diagram
    :align: center
    :width: 120px
.. admonition:: Warning

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. admonition:: Note

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
.. code-block:: toml

    a = 1
b = 2
.. admonition:: Important
