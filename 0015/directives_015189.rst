.. file-id: 15189
.. generated: 2025-11-06T03:45:03.702413Z

Directive Stress Suite
======================

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 10

.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. admonition:: Warning

    Curabitur sodales ligula in libero.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.
.. note::

    Curabitur sodales ligula in libero.

.. separator: 7

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: python
print('no indent under code-block')
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_69.png
    :align: center
    :width: 120px

    Caption with :code:`inline`.
.. figure:: /images/fig_30.png
    :align: center
    :width: 240px

    Sample caption.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::

    Curabitur sodales ligula in libero.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: /images/example_1.png
    :alt: figure
    :align: right
    :width: 120px
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 2

.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 5

.. code-block:: yaml

    key: value
.. note::

    Curabitur sodales ligula in libero.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 7

.. code-block:: bash

    echo hello

.. separator: 4

.. admonition:: Warning

    Duis sagittis ipsum. Praesent mauris.
.. code-block:: toml

    a = 1
b = 2

.. separator: 7

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: rust

    fn main() { println!("hello"); }
.. image:: /images/example_3.png
    :alt: diagram
    :align: left
    :width: 50%
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_2.png
    :alt: example
    :align: center
    :width: 120px

.. separator: 1

.. note::

    Fusce nec tellus sed augue semper porta.
Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/fig_64.png
    :align: left
    :width: 480px

    Performance case.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 1

.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Nulla quis sem at nibh elementum imperdiet.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 3

.. admonition:: Heads up

    Curabitur sodales ligula in libero.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.
.. image:: /images/example_4.png
    :alt: diagram
    :align: left
    :width: 75%
.. code-block:: text

    console.log("hello")
.. admonition:: FYI

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: rust

    fn main() { println!("hello"); }
.. figure:: /images/fig_34.png
    :align: left
    :width: 240px

    Caption with :code:`inline`.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 6

.. figure:: /images/fig_52.png
    :align: right
    :width: 75%

    Test only.
.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
