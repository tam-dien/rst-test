.. file-id: 9901
.. generated: 2025-11-06T03:45:02.763567Z

Directive Stress Suite
======================

.. code-block:: python

    print('hello')

.. separator: 10

.. code-block:: python
print('no indent under code-block')
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 7

.. code-block:: python
print('no indent under code-block')
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: python
print('no indent under code-block')

.. separator: 1

.. code-block:: yaml

    key: value
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_2.png
    :alt: diagram
    :align: right
    :width: 75%
.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Curabitur sodales ligula in libero.
.. code-block:: rust

    fn main() { println!("hello"); }
.. figure:: /images/fig_58.png
    :align: left
    :width: 75%

    Performance case.
.. figure:: /images/fig_60.png
    :align: center
    :width: 480px

    Caption with :code:`inline`.
.. image:: /images/example_2.png
    :alt: diagram
    :align: center
    :width: 480px
.. image:: /images/example_9.png
    :alt: figure
    :align: right
    :width: 120px

.. separator: 5

.. figure:: /images/fig_53.png
    :align: right
    :width: 120px

    Caption with :code:`inline`.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_75.png
    :align: right
    :width: 50%

    Sample caption.
.. admonition:: Important

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.
.. note::

    Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.
.. code-block:: bash

    echo hello
.. admonition:: FYI

    Curabitur sodales ligula in libero.
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 1

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Nulla quis sem at nibh elementum imperdiet.
Fusce nec tellus sed augue semper porta.
.. code-block:: json

    { "k": "v" }
.. figure:: /images/fig_84.png
    :align: left
    :width: 75%

    Caption with *emphasis*.
.. admonition:: Important

    Nulla quis sem at nibh elementum imperdiet.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: python

    print('hello')
.. image:: /images/example_7.png
    :alt: example
    :align: center
    :width: 50%
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: json

    { "k": "v" }

.. separator: 6

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_76.png
    :align: right
    :width: 480px

    Caption with :code:`inline`.
.. note::

    Fusce nec tellus sed augue semper porta.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 8

.. figure:: /images/fig_21.png
    :align: center
    :width: 480px

