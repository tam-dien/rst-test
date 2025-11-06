.. file-id: 15083
.. generated: 2025-11-06T03:45:03.683816Z

Directive Stress Suite
======================

.. code-block:: python
print('no indent under code-block')
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 6

.. code-block:: toml

    a = 1
b = 2
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 3

.. image:: /images/example_3.png
    :alt: figure
    :align: right
    :width: 480px
.. admonition:: Important

    Duis sagittis ipsum. Praesent mauris.

.. separator: 9

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: toml

    a = 1
b = 2
.. code-block:: toml

    a = 1
b = 2
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 2

.. admonition:: Warning

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: json

    { "k": "v" }
.. image:: /images/example_1.png
    :alt: example
    :align: center
    :width: 75%
.. admonition:: Heads up

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: json

    { "k": "v" }
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: python

    print('hello')

.. separator: 7

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_38.png
    :align: right
    :width: 75%

    Caption with :code:`inline`.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 8

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_64.png
    :align: left
    :width: 120px

    Sample caption.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 8

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_8.png
    :alt: figure
    :align: right
    :width: 240px
.. admonition:: Warning

    Curabitur sodales ligula in libero.
Curabitur sodales ligula in libero.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: bash

    echo hello
.. figure:: /images/fig_61.png
    :align: left
    :width: 480px

    Performance case.

.. separator: 2

.. image:: /images/example_6.png
    :alt: diagram
    :align: center
    :width: 50%
.. admonition:: Important

    Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_52.png
    :align: left
    :width: 75%

    Caption with *emphasis*.
.. figure:: /images/fig_71.png
    :align: center
    :width: 120px

    Demo figure.
.. code-block:: rust

    fn main() { println!("hello"); }
.. note::
    First line.
    Second line.
