.. file-id: 68799
.. generated: 2025-11-06T03:45:14.330088Z

Directive Stress Suite
======================

.. code-block:: yaml

    key: value
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_3.png
    :alt: example
    :align: left
    :width: 240px

.. separator: 1

.. code-block:: text

    console.log("hello")
.. code-block:: yaml

    key: value
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: python

    print('hello')
.. note::

    Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_5.png
    :alt: diagram
    :align: left
    :width: 120px
.. image:: /images/example_9.png
    :alt: diagram
    :align: center
    :width: 240px
.. note::

    Fusce nec tellus sed augue semper porta.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 8

.. code-block:: text

    console.log("hello")
.. image:: /images/example_3.png
    :alt: diagram
    :align: right
    :width: 50%
.. figure:: /images/fig_28.png
    :align: center
    :width: 75%

    Sample caption.
.. admonition:: Warning

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: json

    { "k": "v" }
.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_5.png
    :alt: example
    :align: left
    :width: 120px
.. image:: /images/example_4.png
    :alt: figure
    :align: center
    :width: 240px
.. code-block:: rust

    fn main() { println!("hello"); }
.. figure:: /images/fig_94.png
    :align: center
    :width: 75%

    Caption with :code:`inline`.
.. image:: /images/example_9.png
    :alt: diagram
    :align: right
    :width: 480px
.. admonition:: Heads up

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 8

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_6.png
    :alt: example
    :align: left
    :width: 50%

.. separator: 5

.. admonition:: Important

    Curabitur sodales ligula in libero.
Curabitur sodales ligula in libero.
.. admonition:: Warning

    Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.

.. separator: 4

.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. admonition:: Heads up

    Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: toml

    a = 1
b = 2
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_76.png
    :align: center
    :width: 480px

    Demo figure.
.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python
print('no indent under code-block')
.. code-block:: python

    print('hello')
.. image:: /images/y.png
    :width: 120px
    :width: 240px
