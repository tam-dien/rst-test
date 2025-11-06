.. file-id: 53525
.. generated: 2025-11-06T03:45:10.714587Z

Directive Stress Suite
======================

.. image:: /images/example_9.png
    :alt: icon
    :align: right
    :width: 240px
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_1.png
    :alt: example
    :align: center
    :width: 240px
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 4

.. code-block:: rust

    fn main() { println!("hello"); }
.. image:: /images/example_6.png
    :alt: diagram
    :align: center
    :width: 240px
.. admonition:: FYI

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 1

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_4.png
    :alt: diagram
    :align: left
    :width: 240px
.. code-block:: bash

    echo hello
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. admonition:: Important

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/example_3.png
    :alt: figure
    :align: center
    :width: 50%
.. figure:: /images/fig_62.png
    :align: left
    :width: 240px

    Sample caption.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 1

.. code-block:: python
print('no indent under code-block')
.. admonition:: Important

    Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: json

    { "k": "v" }
.. admonition:: FYI

    Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Duis sagittis ipsum. Praesent mauris.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.
.. admonition:: Warning

    Fusce nec tellus sed augue semper porta.
Nulla quis sem at nibh elementum imperdiet.
Fusce nec tellus sed augue semper porta.
.. note::

    Fusce nec tellus sed augue semper porta.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 9

.. admonition:: FYI

    Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. admonition:: FYI

    Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.

.. separator: 2

.. code-block:: text

    console.log("hello")
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Duis sagittis ipsum. Praesent mauris.
.. admonition:: FYI

    Nulla quis sem at nibh elementum imperdiet.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: /images/example_5.png
    :alt: example
    :align: left
    :width: 240px

.. separator: 6

.. code-block:: toml

    a = 1
b = 2
.. code-block:: json

    { "k": "v" }

.. separator: 7

.. note::

    Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: yaml

    key: value
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::
    First line.
    Second line.
