.. file-id: 10379
.. generated: 2025-11-06T03:45:02.851515Z

Directive Stress Suite
======================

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
.. image:: /images/example_1.png
    :alt: diagram
    :align: left
    :width: 120px
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Important

    Curabitur sodales ligula in libero.
Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 8

.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 8

.. figure:: /images/fig_28.png
    :align: right
    :width: 120px

    Caption with :code:`inline`.
.. image:: /images/example_6.png
    :alt: example
    :align: right
    :width: 240px
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.
.. admonition:: Note

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
.. image:: /images/example_7.png
    :alt: icon
    :align: left
    :width: 120px

.. separator: 4

.. admonition:: Important

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: /images/example_2.png
    :alt: example
    :align: right
    :width: 480px

.. separator: 4

.. figure:: /images/fig_11.png
    :align: center
    :width: 50%

    Caption with :code:`inline`.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_58.png
    :align: left
    :width: 240px

    Sample caption.
.. note::

    Fusce nec tellus sed augue semper porta.
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_16.png
    :align: center
    :width: 50%

    Sample caption.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 2

.. code-block:: bash

    echo hello
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: text

    console.log("hello")
.. image:: /images/example_5.png
    :alt: diagram
    :align: left
    :width: 50%
.. admonition:: FYI

    Fusce nec tellus sed augue semper porta.
Nulla quis sem at nibh elementum imperdiet.
Nulla quis sem at nibh elementum imperdiet.
.. code-block:: python

    print('hello')
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Important

    Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Curabitur sodales ligula in libero.
.. admonition:: FYI

    Fusce nec tellus sed augue semper porta.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 1

.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 2

.. note::

    Duis sagittis ipsum. Praesent mauris.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: yaml

    key: value
.. code-block:: bash

    echo hello
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_25.png
    :align: right
    :width: 120px
