.. file-id: 55809
.. generated: 2025-11-06T03:45:11.149339Z

Directive Stress Suite
======================

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python
print('no indent under code-block')
.. code-block:: json

    { "k": "v" }
.. image:: /images/example_1.png
    :alt: example
    :align: right
    :width: 240px
.. code-block:: yaml

    key: value
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_17.png
    :align: right
    :width: 480px

    Caption with *emphasis*.

.. separator: 8

.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_6.png
    :alt: figure
    :align: right
    :width: 75%
.. admonition:: Note

    Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 1

.. figure:: /images/fig_39.png
    :align: center
    :width: 120px

    Demo figure.
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Heads up

    Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.

.. separator: 2

.. note::

    Duis sagittis ipsum. Praesent mauris.

.. separator: 8

.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: json

    { "k": "v" }
.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 8

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 9

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/fig_65.png
    :align: right
    :width: 75%

    Caption with :code:`inline`.
.. code-block:: yaml

    key: value

.. separator: 5

.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: text

    console.log("hello")
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 9

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: yaml

    key: value
.. image:: /images/example_8.png
    :alt: example
    :align: right
    :width: 50%
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_5.png
    :alt: diagram
    :align: center
    :width: 120px
.. code-block:: python

    print('hello')

.. separator: 3

.. figure:: /images/fig_54.png
    :align: right
    :width: 50%

    Test only.
.. image:: /images/example_6.png
    :alt: diagram
    :align: left
    :width: 240px
.. figure:: /images/fig_17.png
    :align: right
    :width: 75%

    Caption with *emphasis*.
.. code-block:: python
print('no indent under code-block')

.. separator: 6

.. image:: /images/example_1.png
    :alt: icon
