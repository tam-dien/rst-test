.. file-id: 5865
.. generated: 2025-11-06T03:45:02.019695Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2
.. image:: /images/example_4.png
    :alt: diagram
    :align: center
    :width: 50%
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_1.png
    :alt: diagram
    :align: left
    :width: 75%
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 4

.. figure:: /images/fig_38.png
    :align: right
    :width: 240px

    Performance case.
.. figure:: /images/fig_26.png
    :align: right
    :width: 480px

    Caption with :code:`inline`.
.. image:: /images/example_2.png
    :alt: figure
    :align: left
    :width: 240px

.. separator: 9

.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 9

.. admonition:: Heads up

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.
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
    :align: right
    :width: 240px
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Heads up

    Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python
print('no indent under code-block')
.. code-block:: json

    { "k": "v" }

.. separator: 5

.. note::

    Nulla quis sem at nibh elementum imperdiet.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_14.png
    :align: center
    :width: 120px

    Demo figure.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Fusce nec tellus sed augue semper porta.
Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: python
print('no indent under code-block')

.. separator: 8

.. figure:: /images/fig_10.png
    :align: left
    :width: 75%

    Test only.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.
.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: toml

    a = 1
b = 2
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_1.png
    :alt: example
    :align: center
    :width: 240px

.. separator: 6

.. code-block:: yaml

    key: value
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 5

.. code-block:: python
print('no indent under code-block')
.. note::

    Nulla quis sem at nibh elementum imperdiet.
