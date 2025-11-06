.. file-id: 34783
.. generated: 2025-11-06T03:45:07.374938Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 4

.. code-block:: toml

    a = 1
b = 2
.. admonition:: Note

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 2

.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/fig_78.png
    :align: left
    :width: 50%

    Sample caption.

.. separator: 3

.. figure:: /images/fig_65.png
    :align: right
    :width: 50%

    Sample caption.
.. figure:: /images/fig_48.png
    :align: center
    :width: 75%

    Test only.
.. code-block:: json

    { "k": "v" }

.. separator: 7

.. code-block:: text

    console.log("hello")
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: text

    console.log("hello")

.. separator: 9

.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_5.png
    :alt: diagram
    :align: left
    :width: 240px
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: python
print('no indent under code-block')
.. code-block:: rust

    fn main() { println!("hello"); }
.. admonition:: FYI

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/fig_45.png
    :align: center
    :width: 480px

    Sample caption.
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.
.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: FYI

    Curabitur sodales ligula in libero.
.. note::

    Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/example_7.png
    :alt: figure
    :align: right
    :width: 480px
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: toml

    a = 1
b = 2
.. admonition:: Note

    Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.
.. image:: /images/example_7.png
    :alt: diagram
    :align: left
    :width: 50%

.. separator: 9

.. code-block:: python
print('no indent under code-block')
.. code-block:: json

    { "k": "v" }
.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: yaml

    key: value
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 5

.. image:: /images/example_9.png
    :alt: diagram
    :align: right
    :width: 50%
.. code-block:: python
print('no indent under code-block')
.. code-block:: rust

    fn main() { println!("hello"); }
.. image:: /images/example_3.png
    :alt: icon
    :align: right
