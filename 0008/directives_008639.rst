.. file-id: 8639
.. generated: 2025-11-06T03:45:02.514854Z

Directive Stress Suite
======================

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

.. separator: 4

.. note::

    Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/fig_91.png
    :align: right
    :width: 120px

    Sample caption.
.. note::

    Curabitur sodales ligula in libero.
Fusce nec tellus sed augue semper porta.
.. note::

    Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::

    Curabitur sodales ligula in libero.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/example_2.png
    :alt: example
    :align: left
    :width: 240px
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_5.png
    :alt: example
    :align: right
    :width: 480px

.. separator: 10

.. figure:: /images/fig_26.png
    :align: left
    :width: 50%

    Performance case.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_7.png
    :alt: diagram
    :align: right
    :width: 480px
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: yaml

    key: value
.. admonition:: Important

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python
print('no indent under code-block')
.. code-block:: text

    console.log("hello")
.. admonition:: Warning

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
.. image:: /images/example_7.png
    :alt: diagram
    :align: right
    :width: 120px
.. image:: /images/example_5.png
    :alt: diagram
    :align: right
    :width: 480px
.. code-block:: text

    console.log("hello")
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: FYI

    Nulla quis sem at nibh elementum imperdiet.
.. admonition:: FYI

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Nulla quis sem at nibh elementum imperdiet.
Fusce nec tellus sed augue semper porta.

.. separator: 8

.. admonition:: Important

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 8

.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: python
print('no indent under code-block')
.. admonition:: Note

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.
.. code-block:: toml

    a = 1
b = 2
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: bash

    echo hello

.. separator: 6

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_97.png
    :align: right
    :width: 480px

    Caption with *emphasis*.

.. separator: 8

.. figure:: /images/fig_24.png
    :align: center
    :width: 50%

    Caption with *emphasis*.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
