.. file-id: 46674
.. generated: 2025-11-06T03:45:09.525639Z

Directive Stress Suite
======================

.. code-block:: python
print('no indent under code-block')
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: python

    print('hello')
.. note::

    Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. note::

    Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
.. code-block:: python
print('no indent under code-block')
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: yaml

    key: value
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 4

.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 8

.. code-block:: rust

    fn main() { println!("hello"); }
.. note::

    Curabitur sodales ligula in libero.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/fig_22.png
    :align: center
    :width: 75%

    Caption with :code:`inline`.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 1

.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 5

.. figure:: /images/fig_70.png
    :align: left
    :width: 50%

    Caption with *emphasis*.
.. image:: /images/example_9.png
    :alt: example
    :align: center
    :width: 240px
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.
Nulla quis sem at nibh elementum imperdiet.
.. code-block:: python
print('no indent under code-block')
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/fig_83.png
    :align: center
    :width: 50%

    Sample caption.
.. code-block:: bash

    echo hello

.. separator: 2

.. admonition:: Warning

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.
.. admonition:: Note

    Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: json

    { "k": "v" }

.. separator: 8

.. code-block:: python
print('no indent under code-block')

.. separator: 7

.. figure:: /images/fig_12.png
    :align: right
    :width: 240px

    Demo figure.

.. separator: 9

.. code-block:: yaml

    key: value
.. admonition:: Important

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: text

    console.log("hello")
.. code-block:: python
print('no indent under code-block')
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: FYI

    Curabitur sodales ligula in libero.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 6

.. code-block:: toml

    a = 1
b = 2
.. note::

    Curabitur sodales ligula in libero.
.. admonition:: Warning

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 6

.. admonition:: Important

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: FYI

    Nulla quis sem at nibh elementum imperdiet.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: text

