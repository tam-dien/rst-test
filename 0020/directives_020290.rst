.. file-id: 20290
.. generated: 2025-11-06T03:45:04.680989Z

Directive Stress Suite
======================

.. code-block:: bash

    echo hello

.. separator: 3

.. code-block:: python
print('no indent under code-block')
.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 4

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: FYI

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/example_9.png
    :alt: example
    :align: left
    :width: 480px

.. separator: 2

.. figure:: /images/fig_37.png
    :align: center
    :width: 480px

    Test only.
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/example_1.png
    :alt: figure
    :align: left
    :width: 240px
.. code-block:: toml

    a = 1
b = 2
.. image:: /images/example_5.png
    :alt: icon
    :align: center
    :width: 75%
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 4

.. code-block:: yaml

    key: value
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 2

.. admonition:: Note

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. admonition:: Heads up

    Curabitur sodales ligula in libero.

.. separator: 1

.. code-block:: text

    console.log("hello")
.. figure:: /images/fig_58.png
    :align: center
    :width: 75%

    Sample caption.

.. separator: 9

.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_47.png
    :align: right
    :width: 240px

    Caption with :code:`inline`.
.. figure:: /images/fig_60.png
    :align: center
    :width: 75%

    Sample caption.

.. separator: 8

.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 6

.. image:: /images/example_1.png
    :alt: figure
    :align: center
    :width: 75%
.. code-block:: text

    console.log("hello")
.. code-block:: toml

    a = 1
b = 2
.. note::

    Duis sagittis ipsum. Praesent mauris.
.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 8

.. image:: /images/example_7.png
    :alt: diagram
    :align: center
    :width: 480px
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Important

    Fusce nec tellus sed augue semper porta.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 9

.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_6.png
    :alt: example
    :align: left
    :width: 50%
.. figure:: /images/fig_33.png
    :align: right
    :width: 120px

    Demo figure.
.. image:: /images/example_7.png
    :alt: figure
    :align: center
    :width: 240px
