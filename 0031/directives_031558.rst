.. file-id: 31558
.. generated: 2025-11-06T03:45:06.771233Z

Directive Stress Suite
======================

.. code-block:: python
print('no indent under code-block')
.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/fig_32.png
    :align: center
    :width: 480px

    Performance case.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python

    print('hello')
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 4

.. figure:: /images/fig_35.png
    :align: center
    :width: 75%

    Performance case.
.. figure:: /images/fig_50.png
    :align: right
    :width: 120px

    Performance case.
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_58.png
    :align: right
    :width: 50%

    Performance case.

.. separator: 9

.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 2

.. code-block:: yaml

    key: value
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: json

    { "k": "v" }
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 5

.. admonition:: Note

    Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: json

    { "k": "v" }

.. separator: 6

.. image:: /images/example_5.png
    :alt: diagram
    :align: left
    :width: 480px

.. separator: 9

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 10

.. code-block:: rust

    fn main() { println!("hello"); }
.. admonition:: Warning

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 1

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 8

.. image:: /images/example_6.png
    :alt: diagram
    :align: left
    :width: 120px

.. separator: 7

.. admonition:: Important

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.
.. code-block:: text

    console.log("hello")

.. separator: 2

.. figure:: /images/fig_81.png
    :align: left
    :width: 50%

    Performance case.
.. image:: /images/example_7.png
    :alt: diagram
    :align: center
    :width: 120px

.. separator: 2

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python
print('no indent under code-block')
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_43.png
    :align: right
    :width: 75%

    Sample caption.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
