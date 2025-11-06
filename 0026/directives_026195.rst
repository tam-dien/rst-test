.. file-id: 26195
.. generated: 2025-11-06T03:45:05.712876Z

Directive Stress Suite
======================

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 4

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 8

.. admonition:: Important

    Nulla quis sem at nibh elementum imperdiet.
Curabitur sodales ligula in libero.
.. figure:: /images/fig_24.png
    :align: center
    :width: 50%

    Demo figure.
.. figure:: /images/fig_57.png
    :align: right
    :width: 50%

    Sample caption.

.. separator: 8

.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/fig_78.png
    :align: left
    :width: 480px

    Performance case.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 2

.. code-block:: python
print('no indent under code-block')
.. code-block:: rust

    fn main() { println!("hello"); }
.. image:: /images/example_8.png
    :alt: diagram
    :align: right
    :width: 75%
.. admonition:: Important

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 8

.. note::

    Fusce nec tellus sed augue semper porta.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Heads up

    Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: rust

    fn main() { println!("hello"); }
.. admonition:: FYI

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: yaml

    key: value
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 2

.. figure:: /images/fig_64.png
    :align: left
    :width: 50%

    Sample caption.

.. separator: 10

.. image:: /images/example_4.png
    :alt: example
    :align: right
    :width: 120px
.. code-block:: text

    console.log("hello")
.. code-block:: json

    { "k": "v" }
.. figure:: /images/fig_49.png
    :align: left
    :width: 50%

    Caption with *emphasis*.

.. separator: 10

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Duis sagittis ipsum. Praesent mauris.
Nulla quis sem at nibh elementum imperdiet.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: /images/example_5.png
    :alt: figure
    :align: right
    :width: 50%
.. note::

    Duis sagittis ipsum. Praesent mauris.
Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/fig_24.png
    :align: right
    :width: 240px

    Performance case.
.. admonition:: Heads up

    Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 9

.. note::

    Curabitur sodales ligula in libero.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: FYI

    Curabitur sodales ligula in libero.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
.. admonition:: Warning

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Nulla quis sem at nibh elementum imperdiet.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 10

.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample
