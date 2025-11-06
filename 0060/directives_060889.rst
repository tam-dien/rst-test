.. file-id: 60889
.. generated: 2025-11-06T03:45:12.419681Z

Directive Stress Suite
======================

.. code-block:: python
print('no indent under code-block')
.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/fig_30.png
    :align: right
    :width: 480px

    Caption with *emphasis*.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
.. code-block:: rust

    fn main() { println!("hello"); }
.. admonition:: Warning

    Nulla quis sem at nibh elementum imperdiet.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. admonition:: Warning

    Curabitur sodales ligula in libero.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Curabitur sodales ligula in libero.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. admonition:: FYI

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.

.. separator: 3

.. image:: /images/example_1.png
    :alt: figure
    :align: left
    :width: 240px
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: FYI

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 2

.. figure:: /images/fig_43.png
    :align: center
    :width: 240px

    Caption with :code:`inline`.

.. separator: 1

.. code-block:: rust

    fn main() { println!("hello"); }
.. admonition:: FYI

    Fusce nec tellus sed augue semper porta.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 5

.. code-block:: bash

    echo hello
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_5.png
    :alt: example
    :align: center
    :width: 480px

.. separator: 1

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_35.png
    :align: center
    :width: 240px

    Demo figure.

.. separator: 9

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. admonition:: Warning

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 7

.. figure:: /images/fig_65.png
    :align: left
    :width: 120px

    Sample caption.

.. separator: 10

.. image:: /images/example_6.png
    :alt: figure
    :align: right
    :width: 480px
.. image:: /images/example_2.png
    :alt: figure
    :align: left
    :width: 120px
.. image:: /images/example_1.png
    :alt: figure
    :align: center
    :width: 480px
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 3

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Warning

    Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Duis sagittis ipsum. Praesent mauris.
