.. file-id: 35701
.. generated: 2025-11-06T03:45:07.524853Z

Directive Stress Suite
======================

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 3

.. code-block:: text

    console.log("hello")
.. image:: /images/example_2.png
    :alt: example
    :align: left
    :width: 480px
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_3.png
    :alt: figure
    :align: left
    :width: 75%
.. image:: /images/example_6.png
    :alt: icon
    :align: right
    :width: 120px
.. code-block:: bash

    echo hello

.. separator: 4

.. figure:: /images/fig_74.png
    :align: right
    :width: 480px

    Sample caption.
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_67.png
    :align: center
    :width: 120px

    Demo figure.

.. separator: 9

.. image:: /images/example_2.png
    :alt: figure
    :align: left
    :width: 120px
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_15.png
    :align: right
    :width: 75%

    Demo figure.
.. admonition:: FYI

    Fusce nec tellus sed augue semper porta.
.. image:: /images/example_8.png
    :alt: diagram
    :align: center
    :width: 480px
.. image:: /images/example_9.png
    :alt: diagram
    :align: right
    :width: 240px

.. separator: 7

.. code-block:: yaml

    key: value
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: bash

    echo hello

.. separator: 6

.. figure:: /images/fig_12.png
    :align: right
    :width: 120px

    Performance case.
.. figure:: /images/fig_76.png
    :align: center
    :width: 75%

    Test only.

.. separator: 2

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_3.png
    :alt: icon
    :align: right
    :width: 50%
.. code-block:: python
print('no indent under code-block')

.. separator: 10

.. code-block:: bash

    echo hello

.. separator: 3

.. image:: /images/example_6.png
    :alt: diagram
    :align: left
    :width: 480px
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_7.png
    :alt: icon
    :align: center
    :width: 75%
.. note::

    Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 10

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: Note

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/fig_30.png
    :align: left
    :width: 75%

    Caption with *emphasis*.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: Heads up

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: python
print('no indent under code-block')
.. code-block:: text

    console.log("hello")
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample
