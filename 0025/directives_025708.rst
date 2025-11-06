.. file-id: 25708
.. generated: 2025-11-06T03:45:05.615916Z

Directive Stress Suite
======================

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 9

.. image:: /images/example_6.png
    :alt: figure
    :align: left
    :width: 75%
.. figure:: /images/fig_38.png
    :align: center
    :width: 480px

    Test only.

.. separator: 2

.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 2

.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 3

.. admonition:: Warning

    Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Fusce nec tellus sed augue semper porta.
.. admonition:: FYI

    Duis sagittis ipsum. Praesent mauris.
Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.

.. separator: 8

.. code-block:: python

    print('hello')
.. figure:: /images/fig_92.png
    :align: center
    :width: 240px

    Caption with :code:`inline`.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_3.png
    :alt: example
    :align: left
    :width: 50%

.. separator: 2

.. code-block:: rust

    fn main() { println!("hello"); }
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. admonition:: Heads up

    Fusce nec tellus sed augue semper porta.
.. figure:: /images/fig_29.png
    :align: right
    :width: 75%

    Performance case.

.. separator: 4

.. figure:: /images/fig_39.png
    :align: left
    :width: 240px

    Caption with *emphasis*.
.. code-block:: rust

    fn main() { println!("hello"); }
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_2.png
    :alt: icon
    :align: center
    :width: 120px
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 8

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 8

.. admonition:: FYI

    Fusce nec tellus sed augue semper porta.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 3

.. code-block:: python
print('no indent under code-block')

.. separator: 6

.. code-block:: text

    console.log("hello")

.. separator: 2

.. admonition:: Warning

    Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/fig_72.png
    :align: right
    :width: 240px

    Performance case.
.. admonition:: Important

    Nulla quis sem at nibh elementum imperdiet.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 9

.. figure:: /images/fig_13.png
    :align: center
    :width: 75%

    Sample caption.
.. image:: /images/example_6.png
    :alt: icon
    :align: left
    :width: 50%
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample
