.. file-id: 58328
.. generated: 2025-11-06T03:45:11.731206Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2

.. separator: 9

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: bash

    echo hello
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 7

.. code-block:: python
print('no indent under code-block')
.. code-block:: python
print('no indent under code-block')

.. separator: 6

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: yaml

    key: value
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: json

    { "k": "v" }

.. separator: 6

.. code-block:: rust

    fn main() { println!("hello"); }
.. admonition:: Warning

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.
.. code-block:: python
print('no indent under code-block')
.. admonition:: Warning

    Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.
.. admonition:: Heads up

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Fusce nec tellus sed augue semper porta.
.. note::

    Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Warning

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: text

    console.log("hello")
.. image:: /images/example_9.png
    :alt: icon
    :align: left
    :width: 240px

.. separator: 8

.. code-block:: json

    { "k": "v" }
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 7

.. image:: /images/example_6.png
    :alt: icon
    :align: center
    :width: 480px
.. image:: /images/example_6.png
    :alt: figure
    :align: center
    :width: 120px
.. admonition:: Note

    Nulla quis sem at nibh elementum imperdiet.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.

.. separator: 9

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: Heads up

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.

.. separator: 5

.. image:: /images/example_3.png
    :alt: figure
    :align: left
    :width: 240px
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_56.png
    :align: center
    :width: 50%

    Sample caption.
.. admonition:: FYI

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
.. code-block:: yaml

    key: value
.. figure:: /images/fig_39.png
    :align: center
    :width: 50%

    Sample caption.
.. figure:: /images/fig_42.png
    :align: left
    :width: 120px

    Caption with *emphasis*.
.. admonition:: Heads up

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::
    First line.
    Second line.
