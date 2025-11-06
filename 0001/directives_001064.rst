.. file-id: 1064
.. generated: 2025-11-06T03:45:01.220504Z

Directive Stress Suite
======================

.. code-block:: python
print('no indent under code-block')
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 3

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 3

.. figure:: /images/fig_51.png
    :align: center
    :width: 120px

    Sample caption.
.. code-block:: python

    print('hello')

.. separator: 9

.. note::

    Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Note

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Note

    Curabitur sodales ligula in libero.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. note::

    Duis sagittis ipsum. Praesent mauris.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::

    Fusce nec tellus sed augue semper porta.
.. figure:: /images/fig_15.png
    :align: right
    :width: 120px

    Caption with *emphasis*.

.. separator: 10

.. figure:: /images/fig_63.png
    :align: left
    :width: 480px

    Caption with :code:`inline`.
.. note::

    Fusce nec tellus sed augue semper porta.
Nulla quis sem at nibh elementum imperdiet.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 6

.. admonition:: FYI

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 3

.. code-block:: python

    print('hello')

.. separator: 4

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 9

.. note::

    Curabitur sodales ligula in libero.
.. code-block:: yaml

    key: value
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 10

.. figure:: /images/fig_48.png
    :align: left
    :width: 480px

    Demo figure.
.. code-block:: python
print('no indent under code-block')

.. separator: 6

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: rust

    fn main() { println!("hello"); }
.. image:: /images/example_4.png
    :alt: example
    :align: center
    :width: 50%
.. image:: /images/example_6.png
    :alt: diagram
    :align: center
    :width: 50%

.. separator: 5

.. image:: /images/example_9.png
    :alt: diagram
    :align: center
    :width: 240px
.. image:: /images/example_2.png
    :alt: example
    :align: left
    :width: 240px
.. image:: /images/example_1.png
