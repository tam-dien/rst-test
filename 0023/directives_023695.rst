.. file-id: 23695
.. generated: 2025-11-06T03:45:05.245015Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2
.. admonition:: Heads up

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/fig_28.png
    :align: left
    :width: 50%

    Sample caption.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: FYI

    Duis sagittis ipsum. Praesent mauris.
.. note::

    Curabitur sodales ligula in libero.
Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.
.. image:: /images/example_9.png
    :alt: diagram
    :align: center
    :width: 75%
.. admonition:: Heads up

    Fusce nec tellus sed augue semper porta.
.. code-block:: yaml

    key: value
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: rust

    fn main() { println!("hello"); }
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: json

    { "k": "v" }
.. code-block:: toml

    a = 1
b = 2
.. admonition:: Warning

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.

.. separator: 1

.. image:: /images/example_5.png
    :alt: example
    :align: right
    :width: 50%

.. separator: 8

.. code-block:: python
print('no indent under code-block')
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 1

.. admonition:: Heads up

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.

.. separator: 4

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_75.png
    :align: right
    :width: 50%

    Caption with :code:`inline`.
.. admonition:: FYI

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/fig_53.png
    :align: right
    :width: 50%

    Caption with *emphasis*.
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: text

    console.log("hello")
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 1

.. figure:: /images/fig_45.png
    :align: right
    :width: 50%

    Caption with *emphasis*.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 2

.. admonition:: Warning

    Nulla quis sem at nibh elementum imperdiet.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: python
print('no indent under code-block')
.. code-block:: yaml

    key: value
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 7

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: json

    { "k": "v" }
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 9

.. admonition:: Warning

    Curabitur sodales ligula in libero.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_15.png
