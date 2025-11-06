.. file-id: 17567
.. generated: 2025-11-06T03:45:04.187586Z

Directive Stress Suite
======================

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: text

    console.log("hello")
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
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
.. image:: /images/example_6.png
    :alt: diagram
    :align: right
    :width: 75%
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 8

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: text

    console.log("hello")
.. code-block:: yaml

    key: value
.. figure:: /images/fig_18.png
    :align: left
    :width: 75%

    Caption with *emphasis*.
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_5.png
    :alt: example
    :align: center
    :width: 120px
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_5.png
    :alt: example
    :align: center
    :width: 50%
.. code-block:: json

    { "k": "v" }
.. code-block:: python

    print('hello')
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: python
print('no indent under code-block')
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 3

.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Heads up

    Duis sagittis ipsum. Praesent mauris.
Nulla quis sem at nibh elementum imperdiet.
Fusce nec tellus sed augue semper porta.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 8

.. code-block:: python
print('no indent under code-block')
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: toml

    a = 1
b = 2
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: python

    print('hello')
.. note::

    Curabitur sodales ligula in libero.
.. image:: /images/example_3.png
    :alt: diagram
    :align: right
    :width: 480px
.. admonition:: Note

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. note::

    Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/example_1.png
    :alt: example
    :align: left
    :width: 120px
.. note::

    Fusce nec tellus sed augue semper porta.
Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/fig_15.png
    :align: right
    :width: 240px

    Demo figure.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')

.. separator: 10

.. image:: /images/example_3.png
    :alt: diagram
    :align: left
    :width: 75%

.. separator: 8

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 3

.. code-block:: rust

    fn main() { println!("hello"); }

