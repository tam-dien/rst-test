.. file-id: 19110
.. generated: 2025-11-06T03:45:04.464732Z

Directive Stress Suite
======================

.. image:: /images/example_2.png
    :alt: icon
    :align: center
    :width: 480px

.. separator: 3

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Nulla quis sem at nibh elementum imperdiet.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/example_8.png
    :alt: figure
    :align: left
    :width: 240px
.. figure:: /images/fig_48.png
    :align: center
    :width: 75%

    Sample caption.
.. admonition:: Warning

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: python
print('no indent under code-block')
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: yaml

    key: value
.. code-block:: rust

    fn main() { println!("hello"); }
.. figure:: /images/fig_84.png
    :align: center
    :width: 480px

    Caption with *emphasis*.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 7

.. figure:: /images/fig_20.png
    :align: center
    :width: 75%

    Test only.
.. figure:: /images/fig_51.png
    :align: left
    :width: 120px

    Performance case.
.. image:: /images/example_2.png
    :alt: diagram
    :align: left
    :width: 50%
.. figure:: /images/fig_51.png
    :align: center
    :width: 480px

    Caption with *emphasis*.

.. separator: 8

.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. admonition:: Heads up

    Curabitur sodales ligula in libero.
Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.
.. admonition:: Important

    Nulla quis sem at nibh elementum imperdiet.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
Nulla quis sem at nibh elementum imperdiet.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 1

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 3

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: toml

    a = 1
b = 2

.. separator: 9

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_4.png
    :alt: figure
    :align: right
    :width: 75%
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: python

    print('hello')
.. admonition:: Note

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 2

.. admonition:: Warning

    Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: json

    { "k": "v" }
.. figure:: /images/fig_52.png
    :align: center
    :width: 480px

    Caption with :code:`inline`.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.

.. separator: 6

.. ???::
    option1: value
   bad_indent_option: oops
