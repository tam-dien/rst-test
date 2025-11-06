.. file-id: 4709
.. generated: 2025-11-06T03:45:01.814939Z

Directive Stress Suite
======================

.. image:: /images/example_2.png
    :alt: figure
    :align: left
    :width: 480px
.. figure:: /images/fig_56.png
    :align: left
    :width: 120px

    Demo figure.

.. separator: 5

.. code-block:: toml

    a = 1
b = 2
.. admonition:: Heads up

    Curabitur sodales ligula in libero.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: yaml

    key: value
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Important

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 1

.. image:: /images/example_3.png
    :alt: figure
    :align: left
    :width: 240px

.. separator: 2

.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 4

.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_45.png
    :align: left
    :width: 75%

    Performance case.
.. admonition:: Heads up

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 1

.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 2

.. image:: /images/example_8.png
    :alt: example
    :align: right
    :width: 480px

.. separator: 2

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/example_8.png
    :alt: example
    :align: right
    :width: 240px

.. separator: 4

.. image:: /images/example_2.png
    :alt: diagram
    :align: center
    :width: 75%

.. separator: 5

.. admonition:: Important

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: json

    { "k": "v" }
.. admonition:: Note

    Duis sagittis ipsum. Praesent mauris.

.. separator: 6

.. figure:: /images/fig_24.png
    :align: center
    :width: 75%

    Demo figure.

.. separator: 6

.. code-block:: toml

    a = 1
b = 2
.. image:: /images/example_8.png
    :alt: icon
    :align: left
    :width: 480px
.. admonition:: FYI

    Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: toml

    a = 1
b = 2
.. code-block:: text

    console.log("hello")
.. image:: /images/example_3.png
    :alt: icon
    :align: center
    :width: 50%
.. figure:: /images/fig_26.png
    :align: left
    :width: 480px

    Sample caption.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 6

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 2

.. image:: /images/example_6.png
    :alt: example
    :align: right
    :width: 50%
.. image:: /images/example_9.png
    :alt: example
    :align: center
    :width: 120px
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.
.. figure:: /images/fig_42.png
    :align: left
    :width: 50%

    Demo figure.
.. code-block:: python
print('no indent under code-block')
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample
