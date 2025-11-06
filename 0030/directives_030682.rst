.. file-id: 30682
.. generated: 2025-11-06T03:45:06.588276Z

Directive Stress Suite
======================

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: toml

    a = 1
b = 2
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')

.. separator: 1

.. code-block:: text

    console.log("hello")
.. code-block:: json

    { "k": "v" }
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 6

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python

    print('hello')
.. image:: /images/example_5.png
    :alt: example
    :align: right
    :width: 240px
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 7

.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_74.png
    :align: center
    :width: 480px

    Caption with *emphasis*.
.. image:: /images/example_3.png
    :alt: diagram
    :align: right
    :width: 480px

.. separator: 2

.. image:: /images/example_3.png
    :alt: figure
    :align: right
    :width: 120px
.. image:: /images/example_3.png
    :alt: figure
    :align: left
    :width: 75%
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 4

.. code-block:: python
print('no indent under code-block')
.. code-block:: rust

    fn main() { println!("hello"); }
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Duis sagittis ipsum. Praesent mauris.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_80.png
    :align: left
    :width: 50%

    Sample caption.
.. admonition:: Note

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 1

.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: yaml

    key: value
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_1.png
    :alt: figure
    :align: left
    :width: 50%
.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 3

.. image:: /images/example_1.png
    :alt: figure
    :align: right
    :width: 480px
.. admonition:: Important

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: text

    console.log("hello")
.. code-block:: python

    print('hello')
.. code-block:: yaml

    key: value
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Curabitur sodales ligula in libero.
.. code-block:: python
print('no indent under code-block')
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 5

.. note::
    First line.
    Second line.
