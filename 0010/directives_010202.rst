.. file-id: 10202
.. generated: 2025-11-06T03:45:02.821831Z

Directive Stress Suite
======================

.. image:: /images/example_6.png
    :alt: diagram
    :align: center
    :width: 50%
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. admonition:: Heads up

    Nulla quis sem at nibh elementum imperdiet.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/fig_41.png
    :align: right
    :width: 480px

    Demo figure.
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Duis sagittis ipsum. Praesent mauris.

.. separator: 4

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 7

.. image:: /images/example_7.png
    :alt: diagram
    :align: center
    :width: 50%
.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.

.. separator: 6

.. figure:: /images/fig_49.png
    :align: center
    :width: 240px

    Performance case.
.. image:: /images/example_5.png
    :alt: icon
    :align: left
    :width: 480px

.. separator: 7

.. figure:: /images/fig_97.png
    :align: right
    :width: 480px

    Performance case.

.. separator: 9

.. code-block:: rust

    fn main() { println!("hello"); }
.. figure:: /images/fig_97.png
    :align: center
    :width: 480px

    Sample caption.
.. admonition:: Note

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/example_4.png
    :alt: diagram
    :align: right
    :width: 75%
.. code-block:: python
print('no indent under code-block')
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: yaml

    key: value
.. figure:: /images/fig_43.png
    :align: left
    :width: 50%

    Caption with :code:`inline`.
.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 6

.. figure:: /images/fig_87.png
    :align: left
    :width: 120px

    Sample caption.

.. separator: 3

.. figure:: /images/fig_63.png
    :align: right
    :width: 120px

    Performance case.

.. separator: 4

.. figure:: /images/fig_99.png
    :align: center
    :width: 50%

    Demo figure.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_68.png
    :align: right
    :width: 120px

    Performance case.
.. image:: /images/example_8.png
    :alt: diagram
    :align: right
    :width: 240px
.. admonition:: Warning

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 6

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Nulla quis sem at nibh elementum imperdiet.

.. separator: 5

.. admonition:: Note

    Curabitur sodales ligula in libero.
.. figure:: /images/fig_21.png
    :align: right
    :width: 50%

    Caption with *emphasis*.

.. separator: 10

.. code-block:: rust

    fn main() { println!("hello"); }
.. admonition:: FYI

