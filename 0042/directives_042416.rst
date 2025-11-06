.. file-id: 42416
.. generated: 2025-11-06T03:45:08.723503Z

Directive Stress Suite
======================

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_7.png
    :alt: icon
    :align: left
    :width: 480px
.. figure:: /images/fig_15.png
    :align: left
    :width: 480px

    Sample caption.

.. separator: 9

.. note::

    Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 5

.. code-block:: toml

    a = 1
b = 2
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::

    Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 3

.. code-block:: yaml

    key: value
.. note::

    Curabitur sodales ligula in libero.
Curabitur sodales ligula in libero.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_1.png
    :alt: diagram
    :align: left
    :width: 75%
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_37.png
    :align: right
    :width: 240px

    Caption with :code:`inline`.
.. image:: /images/example_2.png
    :alt: icon
    :align: right
    :width: 50%
.. image:: /images/example_7.png
    :alt: icon
    :align: center
    :width: 480px
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_84.png
    :align: center
    :width: 480px

    Performance case.

.. separator: 4

.. admonition:: Warning

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 7

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_39.png
    :align: right
    :width: 480px

    Performance case.
.. code-block:: json

    { "k": "v" }
.. image:: /images/example_2.png
    :alt: figure
    :align: center
    :width: 120px

.. separator: 4

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: yaml

    key: value
.. figure:: /images/fig_49.png
    :align: right
    :width: 480px

    Sample caption.
.. code-block:: text

    console.log("hello")
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_9.png
    :alt: example
    :align: center
    :width: 480px

.. separator: 6

.. note::

    Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: text

    console.log("hello")

