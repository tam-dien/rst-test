.. file-id: 20129
.. generated: 2025-11-06T03:45:04.651067Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2

.. separator: 9

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python

    print('hello')
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: yaml

    key: value
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 1

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_34.png
    :align: left
    :width: 240px

    Sample caption.

.. separator: 6

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: python
print('no indent under code-block')

.. separator: 3

.. code-block:: rust

    fn main() { println!("hello"); }
.. admonition:: Important

    Duis sagittis ipsum. Praesent mauris.
Nulla quis sem at nibh elementum imperdiet.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 9

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_2.png
    :alt: icon
    :align: right
    :width: 240px
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: json

    { "k": "v" }
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: toml

    a = 1
b = 2
.. admonition:: Heads up

    Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: text

    console.log("hello")
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Nulla quis sem at nibh elementum imperdiet.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: FYI

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/example_4.png
    :alt: diagram
    :align: left
    :width: 240px
.. note::

    Nulla quis sem at nibh elementum imperdiet.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: bash

    echo hello
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. admonition:: Heads up

    Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/fig_12.png
    :align: center
    :width: 480px

    Performance case.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 6

.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: FYI

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: /images/fig_92.png
    :align: right
    :width: 75%

    Demo figure.

.. separator: 6

.. note::

    Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: python
print('no indent under code-block')

.. separator: 5

.. admonition:: Heads up

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
