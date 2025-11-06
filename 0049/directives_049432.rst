.. file-id: 49432
.. generated: 2025-11-06T03:45:10.021943Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_56.png
    :align: right
    :width: 480px

    Demo figure.
.. image:: /images/example_1.png
    :alt: figure
    :align: left
    :width: 120px
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/fig_25.png
    :align: left
    :width: 75%

    Caption with :code:`inline`.
.. admonition:: Important

    Nulla quis sem at nibh elementum imperdiet.
Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/fig_16.png
    :align: center
    :width: 75%

    Caption with :code:`inline`.
.. code-block:: python
print('no indent under code-block')
.. code-block:: yaml

    key: value
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_14.png
    :align: center
    :width: 240px

    Demo figure.

.. separator: 4

.. admonition:: Heads up

    Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
.. note::

    Curabitur sodales ligula in libero.
.. admonition:: Important

    Nulla quis sem at nibh elementum imperdiet.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: json

    { "k": "v" }
.. code-block:: python
print('no indent under code-block')
.. code-block:: yaml

    key: value
.. admonition:: Note

    Fusce nec tellus sed augue semper porta.
Duis sagittis ipsum. Praesent mauris.

.. separator: 3

.. admonition:: Warning

    Nulla quis sem at nibh elementum imperdiet.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_9.png
    :alt: icon
    :align: left
    :width: 480px
.. image:: /images/example_1.png
    :alt: figure
    :align: right
    :width: 50%
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Note

    Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/fig_76.png
    :align: right
    :width: 120px

    Test only.
.. admonition:: Heads up

    Duis sagittis ipsum. Praesent mauris.

.. separator: 6

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 5

.. admonition:: Important

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: toml

    a = 1
b = 2
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: bash

    echo hello

.. separator: 7

.. code-block:: rust

    fn main() { println!("hello"); }
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: python
print('no indent under code-block')

.. separator: 4

.. image:: /images/example_8.png
    :alt: diagram
    :align: right
    :width: 120px

.. separator: 1

.. note::

    Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: python
print('no indent under code-block')
.. code-block:: json
