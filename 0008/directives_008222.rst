.. file-id: 8222
.. generated: 2025-11-06T03:45:02.447983Z

Directive Stress Suite
======================

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: /images/example_2.png
    :alt: icon
    :align: center
    :width: 50%
.. image:: /images/example_2.png
    :alt: figure
    :align: left
    :width: 240px

.. separator: 3

.. figure:: /images/fig_45.png
    :align: left
    :width: 75%

    Sample caption.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_5.png
    :alt: diagram
    :align: right
    :width: 50%

.. separator: 4

.. figure:: /images/fig_11.png
    :align: left
    :width: 240px

    Sample caption.
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Duis sagittis ipsum. Praesent mauris.
.. code-block:: bash

    echo hello
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.

.. separator: 5

.. image:: /images/example_4.png
    :alt: icon
    :align: right
    :width: 120px
.. code-block:: toml

    a = 1
b = 2

.. separator: 2

.. note::

    Fusce nec tellus sed augue semper porta.
.. figure:: /images/fig_75.png
    :align: left
    :width: 120px

    Caption with :code:`inline`.
.. image:: /images/example_5.png
    :alt: example
    :align: left
    :width: 240px
.. figure:: /images/fig_55.png
    :align: right
    :width: 480px

    Test only.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/example_9.png
    :alt: icon
    :align: center
    :width: 50%

.. separator: 2

.. figure:: /images/fig_41.png
    :align: right
    :width: 240px

    Performance case.

.. separator: 1

.. code-block:: python
print('no indent under code-block')

.. separator: 1

.. code-block:: rust

    fn main() { println!("hello"); }
.. admonition:: Important

    Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/fig_34.png
    :align: left
    :width: 120px

    Test only.
.. code-block:: bash

    echo hello
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 1

.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 4

.. code-block:: python
print('no indent under code-block')

.. separator: 6

.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_6.png
    :alt: example
    :align: right
    :width: 480px
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_9.png
    :alt: icon
    :align: right
    :width: 240px
.. code-block:: python
print('no indent under code-block')
.. admonition:: FYI

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/example_2.png
    :alt: diagram
    :align: center
    :width: 480px
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_30.png
    :align: left
