.. file-id: 30612
.. generated: 2025-11-06T03:45:06.574135Z

Directive Stress Suite
======================

.. code-block:: rust

    fn main() { println!("hello"); }
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_52.png
    :align: right
    :width: 50%

    Performance case.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: /images/fig_83.png
    :align: right
    :width: 50%

    Sample caption.

.. separator: 2

.. admonition:: Note

    Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/fig_18.png
    :align: right
    :width: 75%

    Sample caption.

.. separator: 10

.. image:: /images/example_7.png
    :alt: example
    :align: left
    :width: 50%
.. figure:: /images/fig_66.png
    :align: left
    :width: 120px

    Caption with :code:`inline`.
.. admonition:: Important

    Fusce nec tellus sed augue semper porta.
Nulla quis sem at nibh elementum imperdiet.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
.. admonition:: Heads up

    Curabitur sodales ligula in libero.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 8

.. code-block:: bash

    echo hello

.. separator: 2

.. image:: /images/example_2.png
    :alt: example
    :align: left
    :width: 240px

.. separator: 9

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: FYI

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Fusce nec tellus sed augue semper porta.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 3

.. admonition:: FYI

    Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/fig_16.png
    :align: center
    :width: 120px

    Demo figure.
.. code-block:: python
print('no indent under code-block')
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: text

    console.log("hello")
.. admonition:: Heads up

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: rust

    fn main() { println!("hello"); }
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.
.. admonition:: Important

    Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/fig_39.png
    :align: left
    :width: 120px

    Caption with *emphasis*.

.. separator: 6

.. admonition:: FYI

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
Fusce nec tellus sed augue semper porta.
.. admonition:: Important

    Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 6

.. admonition:: Warning

    Curabitur sodales ligula in libero.
Fusce nec tellus sed augue semper porta.
.. image:: /images/example_7.png
    :alt: figure
    :align: right
    :width: 75%

.. separator: 3

.. code-block:: rust

    fn main() { println!("hello"); }
.. admonition:: Important

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 3
