.. file-id: 453
.. generated: 2025-11-06T03:45:01.110454Z

Directive Stress Suite
======================

.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
Fusce nec tellus sed augue semper porta.
.. code-block:: rust

    fn main() { println!("hello"); }
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')

.. separator: 5

.. admonition:: Warning

    Fusce nec tellus sed augue semper porta.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 9

.. admonition:: Important

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.
.. image:: /images/example_6.png
    :alt: example
    :align: center
    :width: 50%
.. admonition:: FYI

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_6.png
    :alt: figure
    :align: center
    :width: 240px
.. image:: /images/example_7.png
    :alt: figure
    :align: left
    :width: 120px
.. code-block:: bash

    echo hello
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 6

.. image:: /images/example_8.png
    :alt: diagram
    :align: right
    :width: 120px
.. code-block:: yaml

    key: value
.. image:: /images/example_6.png
    :alt: icon
    :align: left
    :width: 240px

.. separator: 2

.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Nulla quis sem at nibh elementum imperdiet.
Fusce nec tellus sed augue semper porta.
.. code-block:: rust

    fn main() { println!("hello"); }
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 10

.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 2

.. figure:: /images/fig_81.png
    :align: center
    :width: 240px

    Sample caption.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_7.png
    :alt: figure
    :align: center
    :width: 50%

.. separator: 1

.. figure:: /images/fig_36.png
    :align: center
    :width: 240px

    Test only.

.. separator: 2

.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::

    Curabitur sodales ligula in libero.
.. figure:: /images/fig_31.png
    :align: right
    :width: 480px

    Caption with :code:`inline`.
.. image:: /images/example_6.png
    :alt: diagram
    :align: right
    :width: 50%

.. separator: 1

.. image:: /images/example_8.png
    :alt: example
    :align: right
    :width: 480px
.. admonition:: Warning

    Nulla quis sem at nibh elementum imperdiet.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/example_5.png
    :alt: icon
    :align: center
    :width: 75%
.. admonition:: Note

    Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.

.. separator: 9

.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 7

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_1.png
    :alt: diagram
    :align: right
    :width: 75%
.. image:: /images/example_2.png
    :alt: example
    :align: center
    :width: 120px
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
