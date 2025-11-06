.. file-id: 43157
.. generated: 2025-11-06T03:45:08.883409Z

Directive Stress Suite
======================

.. code-block:: python
print('no indent under code-block')
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: yaml

    key: value
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 2

.. image:: /images/example_7.png
    :alt: icon
    :align: center
    :width: 480px
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_7.png
    :alt: example
    :align: center
    :width: 75%
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 7

.. image:: /images/example_7.png
    :alt: figure
    :align: center
    :width: 120px
.. admonition:: Heads up

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.
.. figure:: /images/fig_59.png
    :align: left
    :width: 75%

    Sample caption.
.. admonition:: Heads up

    Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/fig_22.png
    :align: center
    :width: 240px

    Demo figure.

.. separator: 2

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 2

.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 4

.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.
.. image:: /images/example_2.png
    :alt: example
    :align: right
    :width: 75%
.. code-block:: python
print('no indent under code-block')
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_18.png
    :align: left
    :width: 50%

    Demo figure.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_2.png
    :alt: figure
    :align: left
    :width: 480px
.. admonition:: Note

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: toml

    a = 1
b = 2
.. code-block:: text

    console.log("hello")

.. separator: 8

.. admonition:: Warning

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
.. code-block:: yaml

    key: value
.. image:: /images/example_1.png
    :alt: figure
    :align: left
    :width: 480px
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 7

.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_60.png
    :align: left
    :width: 75%

    Demo figure.
.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 5

.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Fusce nec tellus sed augue semper porta.
Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
