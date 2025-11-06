.. file-id: 63660
.. generated: 2025-11-06T03:45:13.191469Z

Directive Stress Suite
======================

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')
.. code-block:: python
print('no indent under code-block')
.. code-block:: yaml

    key: value
.. code-block:: toml

    a = 1
b = 2
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Nulla quis sem at nibh elementum imperdiet.
Fusce nec tellus sed augue semper porta.
.. image:: /images/example_7.png
    :alt: figure
    :align: center
    :width: 75%
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Heads up

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 9

.. image:: /images/example_3.png
    :alt: figure
    :align: right
    :width: 50%
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 4

.. code-block:: python
print('no indent under code-block')
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: bash

    echo hello
.. code-block:: python

    print('hello')
.. image:: /images/example_1.png
    :alt: diagram
    :align: right
    :width: 120px
.. image:: /images/example_4.png
    :alt: figure
    :align: left
    :width: 50%

.. separator: 4

.. image:: /images/example_1.png
    :alt: diagram
    :align: center
    :width: 120px
.. image:: /images/example_2.png
    :alt: example
    :align: right
    :width: 50%

.. separator: 10

.. code-block:: python
print('no indent under code-block')
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_12.png
    :align: right
    :width: 480px

    Sample caption.
.. figure:: /images/fig_81.png
    :align: left
    :width: 480px

    Sample caption.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_41.png
    :align: left
    :width: 50%

    Demo figure.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 3

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: toml

    a = 1
b = 2
.. admonition:: Warning

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_37.png
    :align: left
    :width: 480px

    Caption with :code:`inline`.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_73.png
    :align: left
    :width: 480px

    Test only.
.. image:: /images/example_3.png
    :alt: example
    :align: right
