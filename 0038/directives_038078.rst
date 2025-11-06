.. file-id: 38078
.. generated: 2025-11-06T03:45:07.929026Z

Directive Stress Suite
======================

.. code-block:: python
print('no indent under code-block')
.. admonition:: Heads up

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: Note

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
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
.. admonition:: Heads up

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: yaml

    key: value
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: toml

    a = 1
b = 2
.. admonition:: FYI

    Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/fig_67.png
    :align: left
    :width: 480px

    Caption with :code:`inline`.
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Note

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 7

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: toml

    a = 1
b = 2

.. separator: 9

.. note::

    Nulla quis sem at nibh elementum imperdiet.
Fusce nec tellus sed augue semper porta.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: /images/example_3.png
    :alt: figure
    :align: left
    :width: 50%
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 1

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: FYI

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_67.png
    :align: right
    :width: 480px

    Performance case.
.. image:: /images/example_5.png
    :alt: icon
    :align: center
    :width: 240px
.. admonition:: Important

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/fig_54.png
    :align: right
    :width: 240px

    Sample caption.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_99.png
    :align: right
    :width: 75%

    Demo figure.
.. code-block:: bash

    echo hello
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_5.png
    :alt: example
    :align: right
    :width: 480px
.. admonition:: Note

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 4

.. image:: /images/example_5.png
    :alt: figure
    :align: center
    :width: 480px

.. separator: 3

.. figure:: /images/fig_25.png
    :align: right
    :width: 240px

    Performance case.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: toml

    a = 1
