.. file-id: 42005
.. generated: 2025-11-06T03:45:08.654857Z

Directive Stress Suite
======================

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Note

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: /images/example_6.png
    :alt: example
    :align: center
    :width: 240px
.. admonition:: Heads up

    Fusce nec tellus sed augue semper porta.
.. admonition:: Heads up

    Curabitur sodales ligula in libero.
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: yaml

    key: value
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Warning

    Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. admonition:: Heads up

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 9

.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 10

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 8

.. figure:: /images/fig_80.png
    :align: right
    :width: 75%

    Sample caption.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_67.png
    :align: left
    :width: 75%

    Performance case.
.. image:: /images/example_5.png
    :alt: figure
    :align: center
    :width: 50%
.. figure:: /images/fig_99.png
    :align: left
    :width: 75%

    Caption with *emphasis*.
.. admonition:: Warning

    Duis sagittis ipsum. Praesent mauris.

.. separator: 8

.. admonition:: Heads up

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: yaml

    key: value
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Important

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Nulla quis sem at nibh elementum imperdiet.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_67.png
    :align: center
    :width: 75%

    Test only.
.. figure:: /images/fig_31.png
    :align: center
    :width: 480px

    Caption with *emphasis*.
.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: bash

    echo hello
.. figure:: /images/fig_67.png
    :align: right
    :width: 50%

    Demo figure.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: FYI

    Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.
.. code-block:: text

    console.log("hello")
.. code-block:: python
print('no indent under code-block')
.. admonition:: Important

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 8

.. image:: /images/example_9.png
    :alt: diagram
    :align: right
    :width: 75%
.. admonition:: 
    :unknown-opt: foo
