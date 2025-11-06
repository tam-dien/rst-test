.. file-id: 44669
.. generated: 2025-11-06T03:45:09.150039Z

Directive Stress Suite
======================

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_30.png
    :align: left
    :width: 75%

    Demo figure.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 6

.. image:: /images/example_1.png
    :alt: diagram
    :align: center
    :width: 50%
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: yaml

    key: value
.. code-block:: toml

    a = 1
b = 2

.. separator: 10

.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 5

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_1.png
    :alt: example
    :align: left
    :width: 75%
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Fusce nec tellus sed augue semper porta.
Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 6

.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_95.png
    :align: center
    :width: 240px

    Demo figure.

.. separator: 3

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_4.png
    :alt: diagram
    :align: center
    :width: 480px
.. figure:: /images/fig_57.png
    :align: left
    :width: 480px

    Test only.
.. figure:: /images/fig_64.png
    :align: right
    :width: 75%

    Test only.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 9

.. admonition:: Warning

    Nulla quis sem at nibh elementum imperdiet.
Fusce nec tellus sed augue semper porta.

.. separator: 9

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.

.. separator: 8

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: python

    print('hello')

.. separator: 4

.. figure:: /images/fig_50.png
    :align: center
    :width: 50%

    Caption with :code:`inline`.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: python
print('no indent under code-block')
.. code-block:: rust

    fn main() { println!("hello"); }
.. image:: /images/example_8.png
    :alt: figure
    :align: left
    :width: 480px

.. separator: 2

.. admonition:: Heads up

    Nulla quis sem at nibh elementum imperdiet.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/fig_28.png
    :align: center
    :width: 120px

    Sample caption.
.. code-block:: python
    :unknown-opt: foo
