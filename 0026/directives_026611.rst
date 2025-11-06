.. file-id: 26611
.. generated: 2025-11-06T03:45:05.803414Z

Directive Stress Suite
======================

.. note::

    Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_1.png
    :alt: diagram
    :align: right
    :width: 120px
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_9.png
    :alt: icon
    :align: right
    :width: 75%
.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: python
print('no indent under code-block')
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python

    print('hello')

.. separator: 1

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Curabitur sodales ligula in libero.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Important

    Fusce nec tellus sed augue semper porta.
.. image:: /images/example_3.png
    :alt: figure
    :align: right
    :width: 120px

.. separator: 3

.. figure:: /images/fig_76.png
    :align: left
    :width: 240px

    Sample caption.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.
.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_94.png
    :align: left
    :width: 240px

    Demo figure.
.. code-block:: python

    print('hello')
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_57.png
    :align: right
    :width: 50%

    Test only.

.. separator: 9

.. code-block:: bash

    echo hello
.. figure:: /images/fig_92.png
    :align: left
    :width: 120px

    Caption with *emphasis*.
.. admonition:: Note

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
Fusce nec tellus sed augue semper porta.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_8.png
    :alt: icon
    :align: center
    :width: 50%
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_4.png
    :alt: figure
    :align: center
    :width: 120px
.. note::

    Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 9

.. code-block:: python
print('no indent under code-block')
.. admonition:: Warning

    Fusce nec tellus sed augue semper porta.

.. separator: 9

.. figure:: /images/fig_76.png
    :align: right
    :width: 120px

    Caption with :code:`inline`.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_9.png
    :alt: icon
    :align: right
    :width: 120px
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: json

    { "k": "v" }
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_26.png
    :align: right
    :width: 120px

    Performance case.
.. code-block:: yaml

