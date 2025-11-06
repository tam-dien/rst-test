.. file-id: 24797
.. generated: 2025-11-06T03:45:05.452948Z

Directive Stress Suite
======================

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_65.png
    :align: left
    :width: 75%

    Demo figure.
.. figure:: /images/fig_63.png
    :align: left
    :width: 120px

    Caption with :code:`inline`.

.. separator: 7

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 8

.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 3

.. code-block:: python

    print('hello')
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Note

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 10

.. code-block:: rust

    fn main() { println!("hello"); }
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: Heads up

    Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.
.. image:: /images/example_6.png
    :alt: icon
    :align: right
    :width: 75%

.. separator: 6

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_56.png
    :align: right
    :width: 50%

    Test only.
.. note::

    Curabitur sodales ligula in libero.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: text

    console.log("hello")
.. admonition:: Heads up

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 7

.. code-block:: python
print('no indent under code-block')
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 10

.. admonition:: Heads up

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/example_7.png
    :alt: icon
    :align: center
    :width: 75%
.. code-block:: bash

    echo hello
.. image:: /images/example_4.png
    :alt: diagram
    :align: center
    :width: 50%
.. note::

    Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.
Curabitur sodales ligula in libero.
.. code-block:: python
print('no indent under code-block')
.. code-block:: json

    { "k": "v" }
.. code-block:: text

    console.log("hello")
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Important

    Duis sagittis ipsum. Praesent mauris.
.. code-block:: toml

    a = 1
b = 2

.. separator: 7

.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python
print('no indent under code-block')
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_2.png
    :alt: example
    :align: center
    :width: 240px
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_68.png
    :align: left
    :width: 50%

    Caption with :code:`inline`.
.. image:: /images/example_8.png
    :alt: figure
    :align: right
    :width: 75%
.. note::

    Fusce nec tellus sed augue semper porta.
.. code-block:: text

    console.log("hello")
.. image:: /images/example_5.png
    :alt: diagram
    :align: left
    :width: 240px
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: yaml

    key: value
