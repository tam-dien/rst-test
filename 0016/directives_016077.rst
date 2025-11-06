.. file-id: 16077
.. generated: 2025-11-06T03:45:03.869121Z

Directive Stress Suite
======================

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: json

    { "k": "v" }
.. code-block:: text

    console.log("hello")
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Warning

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/fig_12.png
    :align: center
    :width: 50%

    Performance case.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 5

.. figure:: /images/fig_99.png
    :align: center
    :width: 75%

    Sample caption.
.. code-block:: rust

    fn main() { println!("hello"); }
.. admonition:: Heads up

    Duis sagittis ipsum. Praesent mauris.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_5.png
    :alt: icon
    :align: right
    :width: 120px
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 7

.. image:: /images/example_4.png
    :alt: example
    :align: center
    :width: 480px

.. separator: 6

.. image:: /images/example_7.png
    :alt: figure
    :align: center
    :width: 480px
.. note::

    Duis sagittis ipsum. Praesent mauris.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Duis sagittis ipsum. Praesent mauris.

.. separator: 8

.. admonition:: Important

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 10

.. note::

    Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. admonition:: Heads up

    Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 5

.. image:: /images/example_5.png
    :alt: example
    :align: center
    :width: 480px
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 10

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: text

    console.log("hello")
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

.. separator: 5

.. code-block:: text

    console.log("hello")
.. code-block:: bash

    echo hello
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 3

.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_8.png
    :alt: figure
    :align: left
    :width: 75%

.. separator: 7

.. admonition:: Note

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 4

.. figure:: /images/fig_86.png
    :align: right
    :width: 480px

    Sample caption.

.. separator: 6

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
