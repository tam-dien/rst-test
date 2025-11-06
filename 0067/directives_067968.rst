.. file-id: 67968
.. generated: 2025-11-06T03:45:14.137934Z

Directive Stress Suite
======================

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Note

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.

.. separator: 7

.. image:: /images/example_1.png
    :alt: example
    :align: right
    :width: 240px

.. separator: 4

.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/example_6.png
    :alt: figure
    :align: center
    :width: 50%
.. code-block:: yaml

    key: value
.. figure:: /images/fig_29.png
    :align: center
    :width: 480px

    Caption with :code:`inline`.

.. separator: 1

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 9

.. image:: /images/example_3.png
    :alt: diagram
    :align: center
    :width: 120px
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. admonition:: FYI

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/example_5.png
    :alt: icon
    :align: center
    :width: 75%

.. separator: 7

.. figure:: /images/fig_58.png
    :align: left
    :width: 50%

    Demo figure.
.. code-block:: python
print('no indent under code-block')
.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 7

.. image:: /images/example_5.png
    :alt: figure
    :align: right
    :width: 480px
.. image:: /images/example_9.png
    :alt: example
    :align: right
    :width: 240px
.. admonition:: FYI

    Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 8

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Note

    Curabitur sodales ligula in libero.
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_1.png
    :alt: example
    :align: center
    :width: 120px

.. separator: 8

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Note

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: bash

    echo hello
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: json

    { "k": "v" }
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_7.png
    :alt: diagram
    :align: right
    :width: 480px

.. separator: 2

.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 1

.. figure:: /images/fig_37.png
    :align: left
    :width: 240px

    Performance case.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: rust

    fn main() { println!("hello"); }
.. figure:: /images/fig_90.png
    :align: right
    :width: 240px

    Caption with *emphasis*.
.. code-block:: json

    { "k": "v" }
.. no_such::
    option1: value
   bad_indent_option: oops
