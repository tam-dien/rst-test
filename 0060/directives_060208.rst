.. file-id: 60208
.. generated: 2025-11-06T03:45:12.239725Z

Directive Stress Suite
======================

.. figure:: /images/fig_29.png
    :align: center
    :width: 480px

    Demo figure.

.. separator: 1

.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 2

.. image:: /images/example_5.png
    :alt: icon
    :align: right
    :width: 240px
.. code-block:: toml

    a = 1
b = 2
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: json

    { "k": "v" }
.. figure:: /images/fig_60.png
    :align: right
    :width: 120px

    Caption with *emphasis*.

.. separator: 5

.. image:: /images/example_3.png
    :alt: example
    :align: left
    :width: 480px
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: rust

    fn main() { println!("hello"); }
.. image:: /images/example_3.png
    :alt: example
    :align: left
    :width: 120px
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
Nulla quis sem at nibh elementum imperdiet.
.. code-block:: rust

    fn main() { println!("hello"); }
.. figure:: /images/fig_85.png
    :align: left
    :width: 120px

    Performance case.
.. figure:: /images/fig_25.png
    :align: center
    :width: 50%

    Performance case.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 9

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_1.png
    :alt: figure
    :align: right
    :width: 480px
.. image:: /images/example_4.png
    :alt: figure
    :align: right
    :width: 50%
.. note::

    Curabitur sodales ligula in libero.

.. separator: 2

.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 3

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_87.png
    :align: right
    :width: 240px

    Caption with :code:`inline`.
.. admonition:: Warning

    Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 3

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')

.. separator: 3

.. note::

    Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 10

.. figure:: /images/fig_92.png
    :align: left
    :width: 75%

    Test only.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 9

.. image:: /images/example_7.png
    :alt: example
    :align: right
    :width: 240px
.. image:: /images/example_7.png
    :alt: diagram
    :align: right
    :width: 75%
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: python

    print('hello')

.. separator: 6

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_62.png
    :align: left
    :width: 120px

    Caption with :code:`inline`.
