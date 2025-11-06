.. file-id: 27052
.. generated: 2025-11-06T03:45:05.886400Z

Directive Stress Suite
======================

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 8

.. code-block:: json

    { "k": "v" }
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Heads up

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: python
print('no indent under code-block')
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 2

.. admonition:: Heads up

    Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: text

    console.log("hello")
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 4

.. admonition:: Heads up

    Duis sagittis ipsum. Praesent mauris.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_9.png
    :alt: example
    :align: right
    :width: 50%
.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 7

.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. admonition:: Warning

    Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/fig_13.png
    :align: right
    :width: 50%

    Demo figure.
.. code-block:: bash

    echo hello
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 3

.. image:: /images/example_8.png
    :alt: example
    :align: right
    :width: 480px
.. code-block:: bash

    echo hello
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 9

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 4

.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 4

.. figure:: /images/fig_43.png
    :align: center
    :width: 120px

    Caption with *emphasis*.

.. separator: 2

.. figure:: /images/fig_25.png
    :align: left
    :width: 240px

    Performance case.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. admonition:: FYI

    Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_26.png
    :align: left
    :width: 50%

    Test only.

.. separator: 8

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_1.png
    :alt: example
    :align: left
    :width: 240px
.. invalid-directive::
    option1: value
