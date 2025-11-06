.. file-id: 29274
.. generated: 2025-11-06T03:45:06.281454Z

Directive Stress Suite
======================

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 9

.. note::

    Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: toml

    a = 1
b = 2
.. code-block:: yaml

    key: value

.. separator: 6

.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: rust

    fn main() { println!("hello"); }
.. image:: /images/example_6.png
    :alt: diagram
    :align: center
    :width: 480px
.. code-block:: python

    print('hello')
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_12.png
    :align: center
    :width: 480px

    Caption with :code:`inline`.
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: yaml

    key: value
.. code-block:: text

    console.log("hello")
.. admonition:: FYI

    Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.
.. image:: /images/example_3.png
    :alt: figure
    :align: right
    :width: 75%

.. separator: 6

.. figure:: /images/fig_53.png
    :align: center
    :width: 240px

    Caption with *emphasis*.

.. separator: 1

.. admonition:: Heads up

    Curabitur sodales ligula in libero.

.. separator: 2

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Heads up

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Duis sagittis ipsum. Praesent mauris.
.. admonition:: Note

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Duis sagittis ipsum. Praesent mauris.

.. separator: 7

.. figure:: /images/fig_20.png
    :align: left
    :width: 75%

    Demo figure.

.. separator: 9

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 7

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: json

    { "k": "v" }
.. figure:: /images/fig_68.png
    :align: right
    :width: 75%

    Sample caption.
.. code-block:: rust

    fn main() { println!("hello"); }
.. image:: /images/example_2.png
    :alt: figure
    :align: left
    :width: 50%

.. separator: 5

.. code-block:: bash

    echo hello

.. separator: 6

.. code-block:: python
print('no indent under code-block')
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_40.png
    :align: left
    :width: 240px

    Performance case.
.. admonition:: FYI

    Fusce nec tellus sed augue semper porta.
Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.
.. admonition:: Warning

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
