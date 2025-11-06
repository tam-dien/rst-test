.. file-id: 62426
.. generated: 2025-11-06T03:45:12.854621Z

Directive Stress Suite
======================

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_33.png
    :align: center
    :width: 240px

    Test only.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. admonition:: FYI

    Duis sagittis ipsum. Praesent mauris.
.. image:: /images/example_3.png
    :alt: figure
    :align: left
    :width: 480px
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 2

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 4

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 6

.. code-block:: yaml

    key: value
.. figure:: /images/fig_88.png
    :align: left
    :width: 120px

    Sample caption.
.. admonition:: FYI

    Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.
Fusce nec tellus sed augue semper porta.
.. admonition:: Warning

    Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: python
print('no indent under code-block')
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Curabitur sodales ligula in libero.

.. separator: 7

.. code-block:: yaml

    key: value
.. figure:: /images/fig_72.png
    :align: center
    :width: 120px

    Performance case.

.. separator: 9

.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 1

.. note::

    Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: text

    console.log("hello")
.. code-block:: bash

    echo hello

.. separator: 6

.. figure:: /images/fig_94.png
    :align: center
    :width: 75%

    Sample caption.

.. separator: 4

.. image:: /images/example_7.png
    :alt: example
    :align: left
    :width: 50%
.. figure:: /images/fig_87.png
    :align: center
    :width: 240px

    Caption with :code:`inline`.
.. code-block:: rust

    fn main() { println!("hello"); }
.. note::

    Curabitur sodales ligula in libero.
Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.
.. image:: /images/example_5.png
    :alt: figure
    :align: left
    :width: 480px

.. separator: 6

.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_4.png
    :alt: diagram
    :align: left
    :width: 75%
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 3

.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_4.png
    :alt: figure
    :align: right
    :width: 120px
.. note::

    Fusce nec tellus sed augue semper porta.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 2

.. figure:: /images/fig_61.png
    :align: right
    :width: 75%

    Test only.
