.. file-id: 51989
.. generated: 2025-11-06T03:45:10.455945Z

Directive Stress Suite
======================

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_3.png
    :alt: figure
    :align: right
    :width: 480px
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: toml

    a = 1
b = 2
.. image:: /images/example_3.png
    :alt: diagram
    :align: left
    :width: 75%
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Important

    Fusce nec tellus sed augue semper porta.
Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.

.. separator: 8

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_6.png
    :alt: diagram
    :align: right
    :width: 480px

.. separator: 3

.. code-block:: toml

    a = 1
b = 2
.. code-block:: bash

    echo hello
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: text

    console.log("hello")
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: FYI

    Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: Note

    Curabitur sodales ligula in libero.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 6

.. figure:: /images/fig_14.png
    :align: left
    :width: 240px

    Sample caption.

.. separator: 3

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_35.png
    :align: right
    :width: 75%

    Caption with *emphasis*.
.. image:: /images/example_3.png
    :alt: figure
    :align: right
    :width: 240px
.. admonition:: Note

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_3.png
    :alt: diagram
    :align: right
    :width: 480px
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Nulla quis sem at nibh elementum imperdiet.
.. note::

    Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/example_8.png
    :alt: figure
    :align: right
    :width: 50%
.. code-block:: text

    console.log("hello")

.. separator: 6

.. code-block:: json

    { "k": "v" }

.. separator: 7

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Warning

    Fusce nec tellus sed augue semper porta.
.. note::

    Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 3

.. figure:: /images/fig_51.png
    :align: right
    :width: 480px

    Test only.
