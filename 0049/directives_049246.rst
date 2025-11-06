.. file-id: 49246
.. generated: 2025-11-06T03:45:09.986448Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2

.. separator: 6

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: bash

    echo hello
.. admonition:: Heads up

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 8

.. admonition:: Note

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Curabitur sodales ligula in libero.
.. admonition:: Warning

    Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 9

.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: bash

    echo hello
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 4

.. note::

    Nulla quis sem at nibh elementum imperdiet.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: FYI

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.
.. note::

    Curabitur sodales ligula in libero.
.. note::

    Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.
.. code-block:: rust

    fn main() { println!("hello"); }
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 10

.. code-block:: rust

    fn main() { println!("hello"); }
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_2.png
    :alt: figure
    :align: left
    :width: 480px
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: bash

    echo hello
.. image:: /images/example_9.png
    :alt: diagram
    :align: left
    :width: 480px
.. figure:: /images/fig_95.png
    :align: center
    :width: 50%

    Performance case.
.. code-block:: python
print('no indent under code-block')
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_8.png
    :alt: figure
    :align: left
    :width: 240px
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/fig_95.png
    :align: center
    :width: 75%

    Test only.
.. code-block:: bash

    echo hello
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Fusce nec tellus sed augue semper porta.
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Note

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 10

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 6

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: rust

    fn main() { println!("hello"); }
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_54.png
    :align: right
    :width: 75%

    Caption with :code:`inline`.
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

